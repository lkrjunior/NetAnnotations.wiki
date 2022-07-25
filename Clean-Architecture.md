<hr>

## Backend

### Domain (No dependencies)
&emsp; Interfaces, models, entities, enums, consts, exceptions

### Core/Application (Domain dependency)
&emsp; Implement the core, services, handlers, all using domains interfaces

### Infrastructure (Core/Application dependency or Domain dependency)
&emsp; Implement infrastructure using domain interfaces 

### Controllers/Web (Core/Application dependency)
&emsp; Controllers using core/application

<hr>
<br>
<hr>

## Frontend

### UI (API integration)
&emsp; User interfaces

<hr>