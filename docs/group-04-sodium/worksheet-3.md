# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
|  |  |
|  |  |
|  |  |

#### C. Overall Design Explanation
Our system digitizes the process of replacing broken or lost laboratory items through four classes: Student, IncidentReport, Teacher, and LabRegistrar. The Student submits an IncidentReport containing the details of the incident, such as the item, date, time, location, and students involved. The Teacher reviews and approves the report, then the LabRegistrar processes it and sends replacement instructions. After the Student returns the replacement item, the LabRegistrar accepts it and the report's status is updated. IncidentReport is the center of the design because it connects all the users and lets the system track each case, reducing the need for paper forms and face-to-face signatures.


