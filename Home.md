### 🏁 Welcome to FIPost the open-source, Fontys internal post platform.

This documentation is the main source of documentation for developers working with (or contributing to) the FIPost project. If this is your first time hearing about FIPost. Reading the general README in our main [repository](https://github.com/FontysIPost/FIPost) is a great start and [CONTRIBUTING](https://github.com/FontysIPost/FIPost/blob/master/.github/CONTRIBUTING.md).

### 🧾 Summary

This project aims to modernise the internal post system of Fontys. Currently most of the administrative work is done manually. This project moves these processes to a semi-automated system with similar functionalities as PostNL. Some of the features include: check a package status and tracing locations.

Keep in mind that this project is broader than just the FHICT. The software made will need to scale to manage the administrative post process of the entire Fontys organisation with over 5000 employees and 44.000 students.

This project is part of a long term pilot and is supposed to be developed over multiple semesters by different groups of software students. Transferability is therefore a must.


### 📐Stack
- **Node version:** 14.15.5
- **NPM version:** 6.14.11
- **Frontend:** [VueJS](https://vuejs.org/guide/introduction.html) - HTML/[SCSS](https://sass-lang.com/documentation/syntax)/JavaScript and [TypeScript](https://www.typescriptlang.org/docs/)
- **Backend:** [.NET Core 3.1](https://download.visualstudio.microsoft.com/download/pr/b70ad520-0e60-43f5-aee2-d3965094a40d/667c122b3736dcbfa1beff08092dbfc3/dotnet-sdk-3.1.426-win-x64.exe)

### 📁 Structure and services
- [./ui/](https://github.com/FontysIPost/FIPost/tree/master/ui) Frontend UI of Fontys Internal Post system
- [./api-gateway/](https://github.com/FontysIPost/FIPost/tree/master/api-gateway) API gateway to reroute and log the system of services
- [./authentication-service/](https://github.com/FontysIPost/FIPost/tree/master/authentication-service) Login service
- [./pakketservice/](https://github.com/FIPost/tree/master/pakketservice) Post, Letter and package management
- [./Locatie-service/](https://github.com/FontysIPost/FIPost/tree/master/locatieservice) Track and trace and location register
- [./Personeel-service/](https://github.com/FontysIPost/FIPost/tree/master/personeel-service) Employee management for package registration