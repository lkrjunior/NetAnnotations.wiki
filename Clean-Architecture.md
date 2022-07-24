### Domain (No dependencies)
&emsp; Interfaces, models, entities, enums, consts, exceptions

### Core/Application (Domain dependency)
&emsp; Implement the core, services, all using domains interfaces

### Infrastructure (Core/Application dependency)
&emsp; Implement infrastructure using domain interfaces 

### Controllers/Web (Core/Application dependency)
&emsp; Controllers using core/application

### UI (API integration)
&emsp; User interfaces