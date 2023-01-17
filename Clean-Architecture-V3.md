<hr>

## Backend

### Domain[Entities] (No dependencies)
&emsp; Models, entities, enums, consts, exceptions

### Core/Application[Use Cases] (Domain dependency)
&emsp; Interfaces, implement the core, services, handlers, all using interfaces

### Infrastructure[Infrastructure] (Core/Application dependency)
&emsp; Implement infrastructure using core interfaces 

### Controllers/Web[Controllers] (Core/Application and Infrastructure dependency)
&emsp; Controllers using core/application

<hr>
<br>
<hr>

## Frontend

### UI/WebUI (API integration)
&emsp; User interfaces

<hr>
<br>
<hr>

Link:
https://www.youtube.com/watch?v=79WXPNukkEs

<hr>