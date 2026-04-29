### Company E-R Diagram

Company Data Storage Requirements

TECHIMPACKT:

The company is organized into branches. Each branch has a unique number, a name, and a particular employee who manages it.

The company makes it’s money by selling to clients. Each client has a name and a unique number to identify it.

The foundation of the company is it’s employees. Each employee has a name, birthday, sex, salary and a unique number.

An employee can work for one branch at a time, and each branch will be managed by one of the employees that work there. We’ll also want to keep track of when the current manager started as manager.

An employee can act as a supervisor for other employees at the branch, an employee may also act as the supervisor for employees at other branches. An employee can have at most one supervisor.

A branch may handle a number of clients, with each client having a name and a unique number to identify it. A single client may only be handled by one branch at a time.

Employees can work with clients controlled by their branch to sell them stuff. If nescessary multiple employees can work with the same client. We’ll want to keep track of how many dollars worth of stuff each employee sells to each client they work with.

Many branches will need to work with suppliers to buy inventory. For each supplier we’ll keep track of their name and the type of product they’re selling the branch. A single supplier may supply products to multiple branches.


### E-R Diagram

<img width="1167" height="726" alt="WhatsApp Image 2026-04-28 at 2 24 38 PM" src="https://github.com/user-attachments/assets/9954a6cb-8e82-491f-a815-a489b6eb4b67" />


###  Algorithm of E-R Schema Diagram



### step1: Mapping of Regular Entity types
   for each regular entity type create a relation (table)that includes all the simple attributes of the entity

### step2: Mapping of Weak entity type:
   for each weak entity type create a relation(table) that includes all the simple attributes of the weak entity

### step3: Mapping of binary 1:1 relationship types:
    include one side of the relationship as a foreign key in the other favor total participation

### step4: Mapping of binary 1:N relationship types:
    include the 1 sides primary key as a foreign key on the N side relation(table)

### step5: Mapping of binary M:N relationship types:
   create a new relation (table) who's primary key is a combination of both entity's primary keys. also include any relationship attribtes


<img width="1024" height="575" alt="schem daigram" src="https://github.com/user-attachments/assets/6000e623-9d6a-40b9-bd94-903a0621fe48" />
