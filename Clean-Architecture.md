### Domain (No dependencies)
<p>#### Interfaces, models, entities, enums, consts, exceptions</p>

### Core/Application (Domain dependency)
#### Implement the core, services, all using domains interfaces

### Infrastructure (Core/Application dependency)
#### Implement infrastructure using domain interfaces 

### Controllers/Web (Core/Application dependency)
#### Controllers using core/application

### UI (API integration)
#### User interfaces