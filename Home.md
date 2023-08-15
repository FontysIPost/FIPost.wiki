## 🏁 Welcome to FIPost the open-source, Fontys internal post platform.

This documentation is the main source of documentation for developers working with (or contributing to) the FIPost project. If this is your first time hearing about FIPost. Reading the general README in our main [repository](https://github.com/FontysIPost/FIPost) is a great start and [CONTRIBUTING](https://github.com/FontysIPost/FIPost/blob/master/.github/CONTRIBUTING.md).

## 🧾 Summary

This project aims to modernise the internal post system of Fontys. Currently most of the administrative work is done manually. This project moves these processes to a semi-automated system with similar functionalities as PostNL. Some of the features include: check a package status and tracing locations.

Keep in mind that this project is broader than just the FHICT. The software made will need to scale to manage the administrative post process of the entire Fontys organisation with over 5000 employees and 44.000 students.

This project is part of a long term pilot and is supposed to be developed over multiple semesters by different groups of software students. Transferability is therefore a must.


## 📐Stack
- **Node version:** 14.17.6
- **NPM version:** 6.14.15
- **Frontend:** [VueJS](https://vuejs.org/guide/introduction.html) - HTML/[SCSS](https://sass-lang.com/documentation/syntax)/JavaScript and [TypeScript](https://www.typescriptlang.org/docs/)
- **Backend:** [.NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-6.0.408-windows-x64-installer)

## 📁 Structure and services
### Frontend
- [./Frontend](https://github.com/FontysIPost/Frontend) Frontend UI of Fontys Internal Post system
### Backend
- [./api-gateway/](https://github.com/FontysIPost/FIPost/tree/master/api-gateway) API gateway to reroute and log the system of services
- [./authentication-service/](https://github.com/FontysIPost/FIPost/tree/master/authentication-service) Login service
- [./pakketservice/](https://github.com/FIPost/tree/master/pakketservice) Post, Letter and package management
- [./Locatie-service/](https://github.com/FontysIPost/FIPost/tree/master/locatieservice) Track and trace and location register
- [./EmployeeService/](https://github.com/FontysIPost/FIPost/tree/master/personeel-service) Employee management for package registration