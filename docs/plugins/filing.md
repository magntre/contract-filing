# Filing

`magntre.filing.v1`: a filing plugin holds the tax numbers that a tax authority knows people by, takes figures that
another plugin has worked out, and files them with that authority. The contract is
[`filing.proto`](../../proto/magntre/filing/v1/filing.proto) and this page.

How to call, and what holds for every method here, is in [the index](README.md).

One plugin serves one authority. The contract knows no country: what a country decides, such as which codes exist,
which cases can be filed and what a tax number looks like, the plugin of that country documents. A plugin does not
work out tax or due dates.

In this first version a person downloads the file from the plugin, hands it to the authority, and marks it sent on
the plugin's page. A caller sees that in the [state of the filing](#states). A later version may send by itself, so a
caller never assumes that a person is there.

## Scopes

| Scope | Gives | Methods |
|---|---|---|
| `filing.read` | every method that only reads | `FilingService/GetPeople`, `FilingService/GetFiling` |
| `filing.pay` | registering people, preparing filings about them and their pay, and cancelling those | `FilingService/RegisterPerson`, `FilingService/PreparePersonFiling`, `FilingService/PreparePayFiling`, `FilingService/CancelFiling` |

A grant holds for a whole tenant. A caller granted `filing.read` can read every filing of the tenant, the totals of
pay included, and ask for the state of any person. A caller granted `filing.pay` can rename, file and cancel for every
person and filing of the tenant, whichever plugin made them, and is answered each such filing, its totals included,
when it cancels or repeats one. A caller that corrects filings is granted both. By registering a person again it is also answered the state and the ending of their
tax number.

## Tax numbers

**No method takes or returns a full tax number.** A number is typed into a page that the plugin serves, or loaded by
whoever runs the plugin, and no call answers more than its last 3 digits.

A person is named by `person_ref`, which the caller chooses and keeps: 1 to 128 characters from ASCII letters, digits,
`- _ . : /`, compared byte for byte. It holds no personal data. All plugins of a tenant share these references. A
plugin treats a reference, and a key, as opaque text, never as a path or a part of a file name.

### The person's page

To have a number typed in, the caller first calls `RegisterPerson`, then sends the user's browser to the
`page_url` of the `Person` it answers: an absolute `https` address of a page of the plugin, which holds no personal
data. The caller adds nothing to it.

The page:

- requires the user to sign in to the plugin, and shows only a person of the user's own tenant. Which users of a
  tenant may enter a number is for the plugin to decide and document;
- takes the number typed twice, stores it only if both are the same and it passes the rules of its country, and never shows a stored number back in full;
- accepts a number, and every other change made on a page of the plugin, only by a `POST` sent from that page;
- refuses to be framed by another page, is not cached, loads no script of another origin, and repeats nothing that was typed
  in a refusal;
- leads back to an address that the operator configured in the plugin, never one that came with the request.

The caller trusts nothing that the browser brings back. It asks with `GetPeople`.

## Methods

### `magntre.filing.v1.FilingService/RegisterPerson`

Makes a person known to the plugin, so that the person's page can be opened, and answers the `Person`. `name` is shown
there and on every other page: required, a [name](#values). For a `person_ref` that is already registered it replaces
the name and leaves the number as it is. No method removes a person.

### `magntre.filing.v1.FilingService/GetPeople`

Takes 1 to 1,000 `person_refs` and answers one `Person` for each, in the order asked, a repeated one each time.

| Field | Holds |
|---|---|
| `person_ref` | as asked |
| `tax_number_state` | `TAX_NUMBER_STATE_GIVEN` if the plugin holds a number, `TAX_NUMBER_STATE_NOT_GIVEN` if the person is registered without one, `TAX_NUMBER_STATE_NOT_REGISTERED` otherwise |
| `number_ending` | the last 3 digits of the number; empty if not given |
| `revised_at` | when the number was last entered or changed, a time; empty if not given |
| `page_url` | [the person's page](#the-persons-page); empty if not registered |

`RegisterPerson` answers a `Person` in the same way.

### `magntre.filing.v1.FilingService/PreparePersonFiling`

Prepares a filing, under `external_id`, a [key](#keys), of the details of 1 to 1,000 people who started or left.
`replaces` is optional (see [Correcting](#correcting)). Preparing does not register a person, and a person who is not
registered has no tax number. The authority is given the parts of a name as sent; a plugin does not compare them with
`name`. Each of `people` is:

| Field | Rules |
|---|---|
| `person_ref` | required; once in a request, otherwise `SAME_PERSON_TWICE` |
| `name`, `first_name`, `last_name` | required names: the whole name, and its parts |
| `middle_name` | optional name |
| `born_on` | optional date |
| `started_on` | required date: the first day of the employment |
| `ended_on` | optional date, not before `started_on`: the last day, for a person who leaves |
| `withholding_codes` | 1 to 10 codes, no two alike: how tax is withheld from the person's pay |
| `retirement_status` | optional code: the person's standing in the country's retirement scheme |
| `email` | optional text |
| `mobile_phone`, `daytime_phone` | optional; in each, `country` and a `number` of 1 to 30 ASCII digits are required |
| `postal_address` | optional: `country`, `street` and `city` required, `district` and `postal_code` optional, each a text |

The plugin documents which codes it takes and which of the optional fields its country requires. A field its country
requires that is missing, a code it does not know, or a value its country cannot take is `BAD_LINE`.

A person with no tax number is filed where the country allows it, and otherwise refused with `NUMBER_MISSING`.

### `magntre.filing.v1.FilingService/PreparePayFiling`

Prepares the filing of one pay date, or of a pay date on which nobody was paid.

| Field | Rules |
|---|---|
| `external_id` | a [key](#keys) |
| `pay_date`, `due_on` | required dates: the day of payment, and the day the filing is due, which the caller works out; the plugin takes it as given |
| `final_return` | true to tell the authority this is the employer's last pay filing. The plugin does not refuse a later one for it |
| `nil_return` | true if nobody was paid. Then `lines` is empty; otherwise it has 1 to 1,000 lines. Anything else is `BAD_REQUEST` |
| `lines` | one for each person paid; a `person_ref` once |
| `replaces` | optional: the key of the pay filing this one corrects (see [Correcting](#correcting)) |

Each line:

| Field | Rules |
|---|---|
| `person_ref`, `name` | required. A person who is not registered has no tax number |
| `started_on`, `ended_on` | optional dates of the employment, `ended_on` not before `started_on`. A plugin documents when its country wants one; a missing one is then `BAD_LINE` |
| `period_from`, `period_to` | required dates: the days the pay is for, `period_from` not after `period_to` |
| `pay_cycle` | required: weekly, fortnightly, four-weekly or monthly |
| `minutes_paid` | optional: the time paid for; absent if not recorded, which is not the same as 0 |
| `withholding_code` | required code |
| `one_off_taxed_at_lowest_rate` | true if the line holds a one-off payment taxed at the lowest rate that applies to one |
| `gross` | pay before anything is taken from it |
| `tax_withheld` | tax on the pay |
| `loan_repayment` | taken from the pay towards a loan that is repaid through tax |
| `employee_retirement_contribution` | taken from the pay |
| `employer_retirement_contribution` | paid by the employer on top, before the tax on it |
| `tax_on_employer_contribution` | tax on the employer's contribution; more than that contribution is `BAD_LINE` |

All six amounts are required, zero included. A plugin whose country has no such thing as one of them refuses an
amount other than zero there with `BAD_LINE`.

A line without a tax number is filed where the country allows it for its `withholding_code`, and otherwise refused
with `NUMBER_MISSING`. A country may require the details of a new person before their first pay: until a person filing
that holds them is marked sent, the line is refused with `PERSON_NOT_FILED`. The plugin documents who counts as new.

A second pay filing for a `pay_date` that has one, without `replaces`, is a filing of its own, such as for an extra
pay run, or for the rest of more than 1,000 people.

### `magntre.filing.v1.FilingService/GetFiling`

Answers the `Filing` of `external_id` as it is now.

| Field of a `Filing` | Holds |
|---|---|
| `external_id`, `kind`, `replaces` | as prepared |
| `pay_date` | as prepared; empty for a person filing |
| `state` | see [States](#states) |
| `replaced_by` | the key of the latest filing prepared with `replaces` naming this one and not cancelled; empty if none |
| `newest_standing` | the key of the last prepared filing of its [series](#correcting) that stands, its own if it is that one; empty if none stands |
| `count` | the people or lines in it; 0 for a nil return |
| `pay_totals` | the sum of each amount of the lines; absent for a person filing and a nil return |
| `sent_at` | when it was marked sent, a time; empty until then |
| `page_url` | the page of the plugin where a signed-in user of the tenant downloads it, marks it sent and answers about it: an absolute `https` address, given in every state |

Compare `count` and `pay_totals` with your own figures, and show them: the plugin's page shows the same.

### `magntre.filing.v1.FilingService/CancelFiling`

Cancels a filing that has not been sent, and answers it. A `READY` one becomes `CANCELLED`. A `CANCELLED` or
`SUPERSEDED` one stays as it is, and so does whatever replaces it: see `replaced_by`. A `SENT` one is refused with `ALREADY_SENT`: it can only be corrected. A `DOWNLOADED`
one is refused with `MAY_BE_SENT`, [until a user answers](#downloaded-and-not-marked).

## Keys

A filing is prepared under `external_id`, a key that the caller chooses: 1 to 128 characters from ASCII letters,
digits and `- _ . : /`, compared byte for byte. It is permanent and unique in the tenant, across both kinds, and all
plugins of the tenant share these keys. A calling plugin starts its keys with its own name, such as `payroll/`, and
puts no personal data in them.

A request with the key and content of a stored filing prepares nothing and answers that filing as it is now,
`CANCELLED` and `SUPERSEDED` included, also when another caller repeats it. So after no answer, send the same again,
and read the `state` of what is answered.
To file again what was cancelled, use a new key. A key whose filing has other content is refused with
`ALREADY_EXISTS`. Content is the kind and every field of the request; the order of `people`, of `lines` and of codes
does not count, and an amount counts by its value. A refused request stores nothing and leaves its key unused.

## States

| State | Meaning |
|---|---|
| `FILING_STATE_READY` | a file can be downloaded on the plugin's page |
| `FILING_STATE_DOWNLOADED` | it has been downloaded and not marked sent: the authority may have it |
| `FILING_STATE_SENT` | marked sent. It never changes state again |
| `FILING_STATE_SUPERSEDED` | replaced before it was sent. No file of it is offered |
| `FILING_STATE_CANCELLED` | cancelled by a caller. No file of it is offered |

Only a `DOWNLOADED` filing can be marked sent.

### Downloaded and not marked

The authority may have the file of a `DOWNLOADED` filing, so no caller can cancel or replace it: both are refused with
`MAY_BE_SENT`. The page at its `page_url` asks a user whether the file was handed over. If it was, the filing becomes
`SENT`: it can never be cancelled, only corrected. If it was not, it becomes `READY`, and can be cancelled or replaced.

## Correcting

To correct a filing, prepare a new one under a new key, with `replaces` naming the old one, and with everything that
should stand of it: all its lines or people, not only the changed ones. A pay date filed in several filings is
corrected one filing at a time.

A filing *stands* while it is `READY`, `DOWNLOADED` or `SENT`. A filing prepared without `replaces`, and every filing
that replaces it, directly or through others, are one *series*. `replaces` names a filing of the same kind, and for pay
of the same `pay_date`, that is `READY`, `SENT` or `SUPERSEDED`, and after which no filing of its series that still
stands was prepared. So the next correction names the last prepared one that stands, and the filings of a series that stand
are always on one chain of `replaces`. These are refused, with the reason of the first row that fits:

| `replaces` names | Reason |
|---|---|
| a filing of another kind or `pay_date` | `CANNOT_REPLACE` |
| a `CANCELLED` filing | `FILING_CLOSED` |
| a `SUPERSEDED` filing with a later standing one in its series | `FILING_CLOSED` |
| a `SENT` filing with a later standing one in its series | `CANNOT_REPLACE` |
| a `DOWNLOADED` filing | [`MAY_BE_SENT`](#downloaded-and-not-marked) |

A `READY` filing that is replaced becomes `SUPERSEDED`; a `SENT` one stays `SENT`. If anything in the chain of
`replaces` was sent, the plugin files the new one as a correction of what was sent last: the file of a pay filing also
withdraws a person or line that was sent and is now left out. Leaving a person out of a person filing withdraws nothing that was
sent.

Cancelling a correction changes nothing about a filing it replaced: a `SUPERSEDED` one stays so, and can be replaced
again.

## Values

A date is a day of the calendar written `YYYY-MM-DD`, `1900-01-01` or later. A time is written as RFC 3339 writes it
in UTC, such as `2026-04-01T09:00:00Z`. A `country` is an ISO 3166-1 alpha-3 code.

A name is 1 to 255 Unicode code points and a text 1 to 510 of them, neither with a control character (category Cc), a line or
paragraph separator (Zl, Zp) or a control of the direction of text (U+202A to U+202E, U+2066 to U+2069). A code is
1 to 32 ASCII characters from 0x20 to 0x7E. An empty optional field is absent. A plugin may take less than this, where
its country's filings do, and documents those limits: what it cannot file it refuses, and it changes no value to make it fit.

An amount is a `Money`: `amount` in the currency's smallest unit, as text, `0|[1-9][0-9]*` within a signed 64-bit
integer, and `currency`, an ISO 4217 code. Never read or write it through a floating-point number. An amount past that range, or
a `currency` that is not three upper-case ASCII letters, is `BAD_LINE`. A plugin files one currency, its country's, and
refuses any other three letters with `CURRENCY_MISMATCH`.

## Errors

The trailer `magntre-refusal` holds the reason. An `INVALID_ARGUMENT` about a person or line also has `magntre-line`,
its place in `people` or `lines` counted from 0, and `magntre-field`, the name of the field as `filing.proto` writes it, a field of a message inside
another as `mobile_phone.number`. **No error and no message
holds a number, a name or any other value of the request.**

| Status | Reason | When | What the caller does |
|---|---|---|---|
| `INVALID_ARGUMENT` | `BAD_REQUEST` | a field outside the lines breaks a rule, the number of `person_refs`, `people` or `lines` included unless it is over 1,000; `magntre-field` names it | fixes the request |
| `INVALID_ARGUMENT` | `TOO_MANY_LINES` | more than 1,000 `person_refs`, `people` or `lines` | sends fewer |
| `INVALID_ARGUMENT` | `BAD_LINE` | a field of a person or line breaks a rule | fixes the request |
| `INVALID_ARGUMENT` | `SAME_PERSON_TWICE` | a `person_ref` is twice in `people` or `lines`; `magntre-line` is the later | fixes the request |
| `INVALID_ARGUMENT` | `AMOUNT_OVERFLOW` | the sum of one amount over the lines is past a signed 64-bit integer; no `magntre-line` | splits the filing |
| `ALREADY_EXISTS` | `KEY_USED` | the key has a filing with other content | fixes its records. To correct, uses a new key and `replaces` |
| `NOT_FOUND` | `UNKNOWN_FILING` | the tenant has no filing with `external_id` or `replaces`, also when another tenant has one | fixes the request |
| `FAILED_PRECONDITION` | `FILING_CLOSED` | see [Correcting](#correcting) | asks `GetFiling`, which needs `filing.read`, for the refused `replaces` and replaces its `newest_standing`. Where that is empty, the filing was cancelled: replaces what it replaced, or if it replaced nothing, prepares without `replaces` |
| `FAILED_PRECONDITION` | `CANNOT_REPLACE` | see [Correcting](#correcting) | for another kind or `pay_date`, names a filing of the same; otherwise replaces the `newest_standing` of the refused `replaces`, asked as for `FILING_CLOSED` |
| `FAILED_PRECONDITION` | `MAY_BE_SENT` | `CancelFiling` or `replaces` of a downloaded filing | sends the user to its `page_url` |
| `FAILED_PRECONDITION` | `ALREADY_SENT` | `CancelFiling` of a sent filing | corrects it instead |
| `FAILED_PRECONDITION` | `EMPLOYER_NOT_SET_UP` | a Prepare, before the employer's own details are entered on the plugin's pages | asks the user to enter them there |
| `FAILED_PRECONDITION` | `CURRENCY_MISMATCH` | a currency is not the one the plugin files | fixes its settings |
| `FAILED_PRECONDITION` | `CASE_NOT_SUPPORTED` | the plugin cannot file this case, which it documents | tells the user to file it with the authority |
| `FAILED_PRECONDITION` | `NUMBER_MISSING` | a person has no tax number and the filing needs one | calls `RegisterPerson` if the person is not registered, and has the number typed in on the person's page |
| `FAILED_PRECONDITION` | `PERSON_NOT_FILED` | the details of a new person have not been sent yet | prepares their person filing, waits until it is `SENT` |

### Refused people and lines

A Prepare is all or nothing: one person who cannot be filed refuses it whole, nothing is stored, and the same key works
once the cause is fixed. `CASE_NOT_SUPPORTED`, `NUMBER_MISSING` and `PERSON_NOT_FILED` name every refused person or line
in one answer, in the trailer `magntre-refused-lines`: each reason, a colon and the places counted from 0 in ascending
order, the reasons apart by semicolons, such as `NUMBER_MISSING:0,3;PERSON_NOT_FILED:5`. A place appears once, under
the first of those three reasons that applies to it, and the reasons come in that order. `magntre-refusal` is the first
reason present. At 1,000 places the trailer stays under 4 KiB. A case that is not about one line is in no list.

### Order

A request that breaks several rules is answered for the first of these:

1. the token, its scope, the limit on calls at once and the 4 MiB of the request;
2. any rule answered with `INVALID_ARGUMENT`, of which any one is named;
3. a repeat, or `KEY_USED`;
4. `UNKNOWN_FILING`, then `FILING_CLOSED` or `CANNOT_REPLACE`, then `MAY_BE_SENT`;
5. `EMPLOYER_NOT_SET_UP`;
6. `CURRENCY_MISMATCH`;
7. `CASE_NOT_SUPPORTED`, `NUMBER_MISSING` and `PERSON_NOT_FILED`, together.

Calls that concern the same filing or the same series, that of `replaces` included, happen one after another; one that waits too
long answers `ABORTED`. Every method here is safe to send again after `ABORTED`, `UNAVAILABLE`, `INTERNAL`, a deadline
or no answer at all. A caller waits longer before each new try.

## Not in the contract yet

These can be added without breaking a caller:

- returns that are not about people or pay, such as a sales tax return, with methods of their own under a scope
  `filing.return`;
- sending to the authority by the plugin itself, and the authority's answer;
- removing a person.
