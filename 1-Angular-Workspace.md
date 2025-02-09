# Angular Workspace
- An Angular Workspace serves as a container for one or more related projects (Mono-repo Pattern).
- Suitable to manage multiple Angular Sub-Projects (an individual / independent Single Page Application) in one Main Project.
- Having one **node_modules** folder across projects.
- It consists of configuration files, build tools, and other resources necessary for project development. 

    <img src="https://github.com/user-attachments/assets/fefe03a6-25d7-4b8a-b84b-403010175fe9" width="400" height="400"> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img src="https://github.com/user-attachments/assets/a8955ded-53ab-44e7-a30b-98245d6bb7c1" width="400" height="400">
- That means admin-app / ticketing-app should be build & deployed as separate applications. In local, ng serve admin-app / ng serve ticketing-app should be used.
## Benefits of Single Workspace and Multiple Projects:
- Code Reusability
- Streamlined Development
- Efficient Collaboration

**Creating an empty workspace**  within the main-app workspace 
```bash
 ng new main-app --create-application=false
```

**Creating application(s)**
```bash
 ng generate application admin-app --routing=false --style=scss
```
```bash
 ng generate application ticketing-app --routing=false --style=scss
```

**Creating library**  within the main-app workspace 
```bash
 ng generate library logging-lib
```
All `application(s)` and `libraries` created inside the workspace will be added under projects folder, by default. Which can be overridden during the creation process. `ng generate application ticketing-app --project-root=custom-proj-root`

![image](https://github.com/user-attachments/assets/06d11e28-cdbe-4541-97cc-d98d9f191215)

![image](https://github.com/user-attachments/assets/af6bae87-ef2c-4f00-9e48-e7a2a7eac585)



