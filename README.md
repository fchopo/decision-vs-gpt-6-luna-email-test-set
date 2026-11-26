# Email triage test set: Microsoft-Decision-1.1 vs GPT-6 Luna

A set of 300 synthetic support emails, labeled with an expected category, used to compare
**Microsoft-Decision-1.1** and **GPT-6 Luna** in the Classify node of a Copilot Studio workflow
(accuracy, latency and cost).

All emails are synthetic. They contain no real customer data.

## File

`email_triage_test_set.xlsx`

| Sheet | Content |
|---|---|
| `README` | Category definitions and usage notes |
| `Emails` | The 300 emails, as an Excel table named `EmailTest` |
| `Summary` | Accuracy formulas that fill in when you add the results |

### Columns in `Emails`

| Column | Description |
|---|---|
| `ID` | Ticket id (E001 to E300) |
| `Subject`, `Body` | The email content |
| `ExpectedCategory` | Billing, Technical, Account or Other |
| `Difficulty` | `Clear` or `Ambiguous` |
| `Language` | English, Spanish, Catalan, or a mix |
| `AmbiguityNote` | For ambiguous emails, why the category is not obvious |
| `DecisionModel_Category`, `GPT6Luna_Category` | Empty. Write each model's result here |
| `DecisionModel_Correct`, `GPT6Luna_Correct` | Formulas: 1 if the result matches the expected category, 0 if not |

## Categories

- **Billing**: charges, refunds, invoices, payment methods, renewal prices.
- **Technical**: errors, crashes, slow performance, sync, API and integration problems.
- **Account**: login, MFA, users and permissions, email changes, ownership, account deletion.
- **Other**: sales requests, partnerships, spam, praise, feature ideas, out-of-office, vague messages.

## Mix

- 75 emails per category (300 in total).
- 264 clear emails and 36 deliberately ambiguous ones (two topics in one, very short or vague,
  mixed languages, or easy to confuse with another category).
- Mostly English, with Spanish, Catalan and mixed-language emails.

## Notes

- The expected category is the main ask of each email, as judged by the author. Some of the
  ambiguous ones are debatable, so review them before you rely on the accuracy numbers.
- The clear emails come from templates, so they are easy. Use your own data for a harder test.
