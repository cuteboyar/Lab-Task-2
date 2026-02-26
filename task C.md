✅ TASK B — DEFECT LOGGING (GitHub Issues Format)

Below are 10 properly structured issues.

🐞 Issue 1

Title: Conflict between registration deadline rules
Requirement ID: R2, R3
Defect Type: Inconsistency
Description: R2 prohibits registration after deadline, while R3 allows late registration for 3 days.
Impact: System logic confusion and incorrect implementation.
Suggested Fix: Modify R2 to state “except during approved late registration period.”
Priority: High

🐞 Issue 2

Title: Seat availability conflict
Requirement ID: R4, R5, R16
Defect Type: Inconsistency
Description: System allows registration even when seats are full while also supporting waitlisting.
Impact: Over-enrollment or unclear enrollment logic.
Suggested Fix: Allow waitlisting only when seats are full.
Priority: High

🐞 Issue 3

Title: Prerequisite override unclear
Requirement ID: R7, R8
Defect Type: Inconsistency
Description: One rule blocks registration, another allows override without process definition.
Impact: Business rule confusion.
Suggested Fix: Define instructor approval workflow.
Priority: High

🐞 Issue 4

Title: Schedule conflict exception unclear
Requirement ID: R9, R10
Defect Type: Inconsistency
Description: Conflict prevention contradicts online exception.
Impact: Incorrect validation logic.
Suggested Fix: Define conflict rule with exception clause.
Priority: Medium

🐞 Issue 5

Title: Credit limit rule incomplete
Requirement ID: R11, R12
Defect Type: Incompleteness
Description: Approval workflow not defined.
Impact: System cannot enforce correct credit limits.
Suggested Fix: Add advisor approval process definition.
Priority: Medium

🐞 Issue 6

Title: Confirmation method undefined
Requirement ID: R6
Defect Type: Incompleteness
Description: No method or timing specified.
Impact: Difficult to test.
Suggested Fix: Specify email within 1 minute.
Priority: Medium

🐞 Issue 7

Title: Drop deadline unclear
Requirement ID: R13, R15
Defect Type: Inconsistency
Description: Drop deadline not clearly defined.
Impact: Students may be blocked incorrectly.
Suggested Fix: Define a single drop deadline date.
Priority: High

🐞 Issue 8

Title: Drop fee not specified
Requirement ID: R14
Defect Type: Incompleteness
Description: Fee amount and calculation missing.
Impact: Financial miscalculation.
Suggested Fix: Specify fixed fee or percentage.
Priority: Medium

🐞 Issue 9

Title: Priority enrollment undefined
Requirement ID: R19
Defect Type: Ambiguity
Description: “Final-year” not defined.
Impact: Wrong priority assignment.
Suggested Fix: Define based on earned credit hours.
Priority: Medium

🐞 Issue 10

Title: Performance requirement not measurable
Requirement ID: R20
Defect Type: Unverifiable
Description: “Register quickly” is subjective.
Impact: Cannot test system performance.
Suggested Fix: Define response time under 3 seconds.
Priority: High