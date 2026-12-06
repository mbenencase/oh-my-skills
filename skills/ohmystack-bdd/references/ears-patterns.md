# EARS Patterns — Detailed Reference

## 1. Ubiquitous

**Template:** The [system] shall [response]

**When to use:** Continuous or always-on behavior with no trigger or state condition.

**Examples:**
- The system shall hash all passwords using bcrypt.
- The payment service shall record every transaction with a timestamp.
- The API shall reject requests that lack a valid authentication token.

## 2. Event-driven

**Template:** When [trigger], the [system] shall [response]

**When to use:** The system reacts to a discrete event.

**Examples:**
- When a user submits valid credentials, the system shall authenticate and redirect to the dashboard within 1 second.
- When the order status changes to "shipped", the system shall send a notification email to the customer.
- When a file upload completes, the system shall generate a thumbnail and store it in the media bucket.

## 3. State-driven

**Template:** While [state], the [system] shall [response]

**When to use:** Behavior that applies for the duration of a particular state.

**Examples:**
- While a user session is active, the system shall validate the session token on each request.
- While the battery level is below 20%, the system shall disable background sync.
- While the feature flag "new-checkout" is enabled, the system shall route traffic to the experimental checkout service.

## 4. Optional feature

**Template:** Where [feature is included/enabled], the [system] shall [response]

**When to use:** Behavior that only applies when a specific feature or configuration is present.

**Examples:**
- Where the multi-factor authentication feature is enabled, the system shall require a second factor after successful password validation.
- Where the user has the "premium" plan, the system shall allow unlimited exports.

## 5. Unwanted behaviour

**Template:** If [undesired condition], then the [system] shall [response]

**When to use:** Handling of errors, invalid input, or dangerous situations.

**Examples:**
- If an invalid discount code is applied, then the system shall display an error message and leave the cart total unchanged.
- If the payment gateway times out, then the system shall retry up to three times and mark the order as "payment pending".
- If the uploaded file exceeds 10 MB, then the system shall reject the upload and return a 413 status.

## Combined patterns

You can nest clauses when needed:

- While [state], when [trigger], the system shall [response]
- Where [feature], if [error condition], then the system shall [response]

Keep combinations minimal. Prefer multiple simple requirements over one complex sentence.
