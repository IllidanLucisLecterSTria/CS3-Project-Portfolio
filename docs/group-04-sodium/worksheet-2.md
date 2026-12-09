# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |Student |Submits Incident Report and Replaces broken lab item |
| 2 |Teacher |reviews and approves reports |
| 3 |LabRegistrar |records items, gives instructions, accepts replacement |
| 4 |Lab Item |the broken or lost material |
| 5 |Incident Report |the digital form including student, item, activity date, status, and description of item and why it needs to be replaced |
| 6 |Approval |the digital signature from the teacher |
| 7 |Notification |alerts sent via email to lab registrar, teacher, and student |
| 8 |Replacement Instruction |details on how to replace the item |
| 9 |Replaced Item |the returned item |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 | Student | Submits | Incident Report |
| 2 | Teacher| Review and Approves | Incident Report |
| 3 | Lab Registrar | Reviews | Approved Incident Report |
| 4 | Lab Registrar | Sends | Notification and Replacement Instruction |
| 5 | Student | Send | Replaced Item and Lab Registrar |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Student |The student class represents the primary user of this system. |
| 2 |Lab Registrar |The lab registrar class represents the receiver of the input of the student class. |
| 3 |Teacher |The teacher class represents the approver of the incident report so that the student can proceed. |
| 4 |Incident Report |The incident report class represents input of the student. |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Student

**Purpose:**  
Gives input to the Lab Registrar via equipment

#### Attributes

| Attribute | Description |
|---|---|
|Name |The name of the student |
|Grade |The section/advisor of the student|
|Section |Their grade |

#### Methods

| Method Name | What does it do? |
|---|---|
|Display info |It displays the name, grade, and section of the student |

---

### Class No. 2

**Class Name:** Lab Registrar

**Purpose:**  
Receives input from students and passes it on to the Teacher class.

#### Attributes

| Attribute | Description |
|---|---|
|Name |The name of the lab personnel |

#### Methods

| Method Name | What does it do? |
|---|---|
|Display info |It displays the info of the lab personnel |

---

### Class No. 3

**Class Name:** Teacher

**Purpose:**  
Receives the input from the Lab Registrar and approves the Student for proceeding.

#### Attributes

| Attribute | Description |
|---|---|
|Name |Name of the teacher |
|Subject |Subject of the teacher |
|Position |Position of the teacher |

#### Methods

| Method Name | What does it do? |
|---|---|
|Give Approval |It approves the incident report so that the student can proceed. |

---

### Class No. 4

**Class Name:** Incident Report

**Purpose:**  
The input of the student, which is sent to the Lab Registrar, and other classes.

#### Attributes

| Attribute | Description |
|---|---|
|Name of Object |Name of the equipment |
|Subject |Subject of the experiment |
|Date |Date the object broke |
|Time |Time the object broke |
|Description |Description of object |
|Location |Where the object broke |
|Student/s involved |Names of the students involved |
|School year |School year |

#### Methods

| Method Name | What does it do? |
|---|---|
|Display info |Displays the Name of Object, Subject, Date, Time, Description, Location, Student/s involved, School year |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 |Student |Association |Incident Report |A student creates and submits a report regarding damaged/lost items. |
| 2 |Lab Registrar |Association |Incident Report|The lab registrar will receive, review and control the status of the incident report. |
| 3 |Teacher |Association |Incident Report |The incident report is reviewed by a teacher to give proper approval. |
| 4 |Incident Report |Association |Lab Registrar |The incident report provides the lab registrar with the exact details needed to give replacement instructions. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
