# NS Tools/Framework

Framework is a unopinionated batteries included framework for writing Netsuite SuiteScripts 2.x code. 

It includes the following features
- nsdal: An lite ActiveRecord DAL for working with n/record. Say goodbye to getValue/Text, and say hello to salesOrder.entity and salesOrder.entityText!
- Logger: A helpful addition to the n/log module that allows you to log the entry/exit functions of a namespace automatically.
- Search/Query: A collection of helpful functions for working with n/search and n/query
- Governance management: Helps you easily reschedule tasks, and check the remaining usage.

We also bundle the following optional third party libraries:
- Immutable.js
- Lodash - Deprecated, will by dropped in a future version. Use [Ramda](https://github.com/ramda/ramda) instead!
- Ramda - A functional library which makes it easier to work with N/modules
- momentjs - Deprecated, will be dropped in a future version. use dayjs instead.
- BigNumber - A library for working with large numbers. Tired of seeing 1.1112? Need 5+ degrees of precision? This is the library for you!

NS-Tools/Framework is a fork of exploreconsulting/netsuite-fasttrack-toolkit-ss2.

The original developers have privated the repository/npm package. Original project license is MIT based on the project.json license grant, and issue#4 under the original repository (https://web.archive.org/web/20201019155508/https://github.com/ExploreConsulting/netsuite-fasttrack-toolkit-ss2/issues/4)

# Basic Overview

The framework offers a TypeScript supercharged Netsuite SuiteScript 2.x experience. The core of the framework enhances working n/record, n/search, and n/query.

### Data Access Layer

The data access layer makes working with SuiteScript 2.x n/record a breeze by allowing a record to be represented by a standard TypeScript class.

```typescript
    class SalesOrder extends SalesOrderBase {
        // Custom field not part of the standard Netsuite record
        @FieldType.freeformtext
        custbody_notes: string;
    }

    const order = new SalesOrder(1234);
    log.debug('Notes', order.custbody_notes);

    for (const line of order.item) {
        log.debug('Line:', `${line.item} ${line.rate} ${line.quantity}`);
    }
```

## Breaking changes (users coming from NFT)
- The distribution method has changed from a zip file installed in your project to a git submodule approach. If/when Netsuite supports node_modules we will revisit this approach. You will need to update your build command to copy `framework/thirdparty` to your dist folder.
- All base records have been moved under `DataAccess/BaseRecords`
- All record/sublist field decorators have been moved under `DataAccess/FieldDescriptors`. For now we export this from `Record.ts`/`Sublist.ts`. We may mark these as deprecated in the future.
- ThirdParty libraries are now moved under `thirdparty`. `thirdparty/core` has libraries required for Framework functionality. All other tools have been moved to `thirdparty/optional`. 

## Installation

NS-Tools/Framework plans to offer two ways to use this project. The first method is cloning it as a submodule into your current project. The second way is using the starter template to quickly get your project off the ground!

### Existing Projects

#### Submodule

To install, navigate to your source directory, and run the command `git submodule add -b production --depth 1 git@github.com:ns-tools/framework.git` from the directory you want framework to clone the subfolder into. You'll need to update your build process to copy `framework/thirdparty` to your dist folder since tsc does not copy js files.

For example if you project lives under src you would run `cd src` and then the git submodule command.

To update run the command `git submodule update --remote --merge` to pull in the latest changes to Framework.

#### Build

1. Build the project by running `npm build`
2. Upload the dist/js folder to your file cabinet
3. Copy the dist/declarations files to your project mirroring the same access path in your file cabinet.

### New Projects (using NS-Tools/Framework-Integration base)

1. Fork the NS-Tools/Framework-Integration repository
2. Clone the project
3. Follow the instructions on the readme for the account setup, and building the environment.

#### Pinning Framework version
You can pin a specific version of Framework by using commands similar to these. Note replace {version} with the version number. You can find a list of releases by running `git tag --list`.

1. cd src/Framework
2. git checkout v{version}
3. cd ..
4. git add Framework
5. cd ..
6. git submodule update --remote --merge
5. git commit -m "Updated Framework version to v{version}"
6. git push

## ThirdParty Libraries

### Core Libraries
NS Tools Framework includes the following third party frameworks for core functionality.
- Node-SQL-Parser: We only package the transactsql part of the package.
- Aurelia-Logging: We include this package for `Logger` functionality.
- Aurelia-Logging-Console: We include this package for `Logger` functionality.

### Optional Libraries
We offer the following optional packages. 
- Immutable
- Lodash
- BigNumber
- Moment
- PapaParse
