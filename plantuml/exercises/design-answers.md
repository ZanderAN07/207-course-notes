# Design exercise answers

## Chapter 8, question 1: library analysis

Candidate classes from the nouns are `Library`, `Item`, `Book`, `DVD`, `Member`, `Librarian`, and `Hold`. A reference-only item needs a distinct `ReferenceItem` class because it cannot support borrowing. `LoanableItem` groups the borrowable items; `Book` and `DVD` set different loan periods. `LibraryPerson` can hold information shared by members and librarians, although the specification does not require much shared behaviour. Title, catalogue number, member number, loan period, and late fee are attributes rather than separate classes. The catalogue is a collection owned by `Library`.

The responsibilities are: `Library` stores and finds catalogue items and pending holds; `LoanableItem` records whether it is on loan and who borrowed it; `Member` logs in and requests a hold; `Librarian` adds items and waives fees; `Hold` records the requesting member and item. The corresponding diagram is [library-uml-starter.puml](library-uml-starter.puml).

## Chapter 8, question 2: placing a hold

1. `Member` identifies the chosen `LoanableItem`, collaborating with `Library` to find it by catalogue number.
2. `Member` asks `LoanableItem.isOnLoan()` whether it can currently be held. If it is available, the hold request is rejected because this scenario concerns an item already on loan.
3. `Member` creates a `Hold` containing references to itself and the item.
4. `Library.recordHold` stores the hold so it remains discoverable when the item is returned. It may reject a duplicate request from the same member.
5. When the item is returned, `Library` can find pending holds for that item and notify the next member. Notification is a possible future responsibility; the given scenario ends once the hold is stored.

`LoanableItem` is one candidate for tracking loan status: the answer is easy to ask of an item, but the item must also know its borrower. A separate loan record managed by `Library` is another: it preserves loan history and due dates more naturally, but a status check must search or index those records. The diagram uses the first approach because the specification asks only whether an item is currently on loan.

## Chapter 8, question 3: study-room use case

**Name:** Reserve a study room. **Primary actor:** signed-in student. **Preconditions:** the student is signed in and has selected a room, date, and time. **Trigger:** the student submits the reservation request. **Success outcome:** exactly one reservation exists for that student, room, date, and time, and the student sees a confirmation.

1. The student submits the selected room, date, and time.
2. The system checks availability at submission time.
3. The system records the reservation, preventing another reservation for the same room and time.
4. The system shows the confirmed room, date, and time.

**Extension at step 2:** If another reservation has made the room unavailable, the system records nothing and tells the student that the time is no longer available. The student can choose another room or time.

**Additional extension at step 1:** If the submission lacks a required selection, the system records nothing and asks the student to complete the missing choice.
