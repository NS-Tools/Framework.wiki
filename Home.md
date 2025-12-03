NS Tools Framework
==================

NS-Tools/Framework is a fork of exploreconsulting/netsuite-fasttrack-toolkit-ss2.

The original developers have privated the repository/npm package. Original project license is MIT based on the project.json license grant, and issue#4 under the original repository (https://web.archive.org/web/20201019155508/https://github.com/ExploreConsulting/netsuite-fasttrack-toolkit-ss2/issues/4)

## Breaking changes:
- No current plans on packaging NS Tools, I envision this will become a package we use git submodules on a parent project for. This will allow us to build the framework/bundle it with your existing codebase.
- All base records have been moved under DataAccess/BaseRecords
- All field decorators have been moved under DataAccess/FieldDescriptors. For now we export this from Record.ts, this may be deprecated in the future.

## Installation

NS-Tools/Framework plans to offer two ways to use this project. The first method is cloning it as a submodule into your current project. The second way is using the starter template to quickly get your project off the ground!

### Existing Projects

#### Submodule

To install, navigate to your source directory, and run the command `git submodule add -b production --depth 1 git@github.com:ns-tools/framework.git`.

To update run the command `git submodule update --remote` to pull in the latest changes to Framework.

#### Build

1. Build the project by running `npm build`
2. Upload the dist/js folder to your file cabinet
3. Copy the dist/declarations files to your project mirroring the same access path in your file cabinet.

### New Projects (using NS-Tools/Framework-Integration base)

1. Fork the NS-Tools/Framework-Integration repository
2. Clone the project
3. Copy `.env.example` to `.env`
4. Run `npm run template:initialize` to update the environment based on the .env file. This will handle converting the integration project into your project base.

## ThirdParty Libraries

### Core Libraries
NS Tools Framework includes the following third party frameworks for core functionality.

- Node-SQL-Parser: We only package the transactsql part of the package.
- Aurelia-Logging: We include this package for `Logger` functionality.
- Aurelia-Logging-Console: We include this package for `Logger` functionality.

### Optional Libraries
We offer the following optional packages. To install the optional packages run `npm run thirdparty:provision`, and to update the packages run `npm run thirdparty:update`

- Immutable
- Lodash
- BigNumber
- Moment
