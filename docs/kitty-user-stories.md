# Kitty: User Stories

Status: draft. Stories tagged "hypothesis" have not yet been validated with users. Thresholds written as [X] are set from test results.

## How to read these

- **Story:** one user, one action, one outcome: "As a [user], I want [action], so that [outcome]".
- **Acceptance criteria:** pass/fail checks anyone can run on the live app.
- **Evidence:** observed (seen happening) or hypothesis (believed, not yet validated).

## User

A friend in an Indian friend group who pays for shared outings and wants everyone's share tracked.

## K1. Add an expense by saying it

**Evidence:** hypothesis: typing amount, payer and participants is the friction.

**Story:** As someone who just paid for the group, I want to say "petrol 1200, split with Arun and Ravi", so that the expense is recorded in seconds.

**Acceptance criteria**

- Given the microphone is allowed, when I say the sentence above, then an expense of 1200 is saved with me as payer and Arun and Ravi as participants.
- Given the amount or a name cannot be found in what I said, then nothing is saved and I am asked to fix or retype it.
- Given no microphone is available, then I can enter the same expense by typing.
- On the voice test set, at least [X]% of amount, payer and participant fields are correct.

## K2. Voice capture that survives background noise

**Evidence:** observed. A friend tested Kitty outdoors at a petrol station and voice capture failed because of background noise.

**Story:** As someone paying at a noisy place, I want voice capture to work or fail clearly, so that I never get a wrong or phantom expense.

**Acceptance criteria**

- Given a recording with steady background noise, then at least [X]% of expenses are captured correctly.
- Given a recording with only noise or silence, then no expense is created.
- Given the app is not confident, then it says so and offers retry or typing.
- A noisy test set is kept in the repo and re-run after every speech-model change.

## K3. One settle-up amount per friend, across groups

**Evidence:** observed. Different balances appeared for the same friend in the Friends and Group views, and a payment in one group left a mismatch in another.

**Story:** As someone who shares several groups with the same friend, I want one clear amount owed and an easy way to settle all of it, so that balances never disagree.

**Acceptance criteria**

- Given a friend I share two groups with, then the amount shown for them is the same in the Friends tab and the Group tab.
- Given I choose "everything with this person" and record a payment, then the balance is 0 in every shared group.
- Given a partial payment, then the remaining balance is correct everywhere.
- Amounts display consistently, with no rounded value in one place and an exact value in another.
