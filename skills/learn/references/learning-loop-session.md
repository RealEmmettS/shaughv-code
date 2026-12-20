# Coaching examples

Use a learner's response to decide what to do next. These are alternative
branches of a conversation, not a script to read aloud.

## SQL, five minutes, quiz mode

Give a tiny input that isolates the rule. “Customers has IDs 1 and 2. Orders
has two rows for customer 1 and none for 2. We left join orders onto customers
by customer ID. What rows of (customer ID, order ID) come out if the orders
are A and B?”

Wait for their attempt in an interactive quiz.

- “Two, one per customer.” They may know that both customers survive. Ask
  which order would appear for customer 1. If they need a hint, have them
  draw a line for each match.
- “Two, one per order.” They may understand multiplicity. Ask what the left
  side promises customer 2.
- “Three.” Check the rows if the reasoning is unclear. A correct guess and
  a working rule can produce the same count.
- On a request for the solution, show (1, A), (1, B), (2, NULL). Each match
  generates a row. A left row with no match gets one null-extended row.

For transfer, change only the join to an inner join. Once that distinction is
clear, try a filter on the right table after a left join.

## Writing, feedback mode

A learner wants a warmer opening without weakening a deadline. Their draft
says “Submit the form promptly.” Identify that “promptly” gives the reader
no date. If the brief specifies Friday, offer “Could you send the form by
Friday so we can include your team?” Explain which words preserve the date
and which give the reader a reason. Invite a second version in their own voice
if practicing. Avoid inventing a deadline or motive missing from the brief.

## Music, limited evidence

The learner says their time drifts during a fill. With accessible audio, locate
the beat before the fill and the first downbeat after it. Give a playback
location for the discrepancy. Without audio, propose recording the fill against
a click and comparing those two anchors. A late return alone cannot tell you
whether the fill started late or slowed down. Change one variable, such as
playing the same rhythm on a single drum, before drawing a conclusion.
