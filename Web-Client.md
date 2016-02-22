The web client of the application is developed with Angular 2.
> All described conventions and practices below are project-specific and do not pretend for correctness.

## Contents
1. Naming Conventions
2. Folder Structure

### 1. Naming Conventions

_**Files**_
* **Components** - `nameOfComponent.cmp.ts` (Camel case name + dot + 'cmp' postfix)
* **Directives** - `nameOfDirective.drv.ts` (Camel case name + dot + 'drv' postfix)
* **Template & Styles (HTML & CSS)** - If `nameOfComponent.cmp.ts`, then `name-of-component.html` and `name-of-component.css`
* **Services** - `SomeService.ts` (Pascal case name)
* **Enums** - `AnEnum.ts` (Pascal case name)
* **Interfaces** - `ISomething.ts` ('I' prefix + Pascal case name)

_**Folders**_ - All folders must be named according to Pascal case naming convention (excl. `ng_app` and _major components_)

_**Selectors**_ - Separated by slash (eg. _custom-sel_ - `<custom-sel></custom-sel>` or `<p custom-sel></p>`). If a directive selector, then it must have '_-drv_' postfix. If a component selector, then it must have '_-cmp_' postfix. Note that _major components_ are exclusion when it comes to prefixing with '-cmp'.

### 2. Folder Structure

_**General Overview**_

This is the general overview of the web client folder structure
```
public
├── assets
│   ├── css
│   ├── img
│   └── fonts
└── ng_app
    ├── app
    │   ├── app.cmp.ts
    │   └── app.html
    ├── components
    │   ├── header
    │   ├── md_editor
    │   ├── profile
    │   ├── sidebar
    │   └── windows
    ├── directives
    ├── services
    └── boot.ts
```
* **assets** - All assets used in the client like images, styles (main ones), fonts, etc.
* **ng_app** - Angular 2 application.
* **app** - Folder of the main component of the Ng2 app.
* **components** - Holds all _major components_ of the application. Each single component (eg. `sidebar`) can contain its own directives (they can be either `@Component` or `@Directive`), services, etc.
* **directives** - Global directives for the application (a.k.a. `app`'s directives).
* **services** - Global services for the application (a.k.a. `app`'s services).
* **boot.ts** - Ng2 boot file.


_**Major Components**_

As we already mentioned all major components are located at `ng_app/components` (Note: In some cases a major component can contain another major component - eg. `md_editor`). Folders of these components are named according to Snake case convention (with underscores). Each of major component can contain its own `directives` and/or `services` folder(s). All major components templates and styles are in separated files, named according to the name of that component. Note that "_major component_" is not a specialized Ng2 type of component. It is a name used in the context of this project only.


_**Components**_

If components template and/or styles become too long so that they interfere with the readability of the the code, they must be separated in files in the following way:

If `someComponent.cmp.ts`, then:
```
someComponent.cmp
├── some-component.css
├── some-component.html
└── someComponent.cmp.ts
```


_**Other**_

* All directives (`@Component` and `@Directive`) must be in `directives` folder in their respective scope.
* All services must be in `services` folder within their respective scope.
* All enumerations must be in `enums` folder within their respective scope.
* All interfaces must be in `contracts` folder within their respective scope.
* All validators must be in `validators` folder within their respective scope.