# Sprint-Call-Data-Record
CDR specifies charging functionality and charging management for cellular service providers.
## Project Description
The Sprint-Call-Data-Record project is designed to handle CDR files that contain CDR records, providing offline charging functionality and charging management for cellular service providers. The project enables the processing of large CDR files (1-5 MB) to fulfill customer billing and inter-operator settlement functions.

### Key Features
* Handles CDR files with a header section and a variable-sized CDR data section
* Processes CDR records containing descriptions of charging events such as voice calls and SMS messages
* Supports offline charging, collecting charging information concurrently with resource usage
* Generates CDR files for transfer to the network operator's billing domain

## Tech Stack
### Languages and Frameworks
* C
* Embedded C

### Libraries
* Standard C libraries

## Directory Structure
```markdown
├── .gitignore
├── README.md
├── make
│   └── 4.txt
├── obj
│   └── 5.text
├── bin
│   └── 1.txt
├── src
│   ├── m
│   ├── interoperatorbilling.c
│   ├── interoperatorbilling_test.c
│   ├── demo_test.txt
│   ├── cdrheader.h
│   ├── customerdataprocess_test.c
│   ├── customerdataprocess.c
│   ├── server.c
│   ├── client.c
│   ├── cdrdata.txt
│   ├── login_main_test.c
│   ├── login.c
├── inc
│   └── cdrheader.h
├── data
│   ├── customerbilling.txt
│   ├── cdrdata.txt
│   ├── operatorbilling.txt
│   └── userdetails.txt
```

## Installation and Startup
1. Clone the repository: `git clone https://github.com/your-repo/sprint-call-data-record.git`
2. Navigate to the project directory: `cd sprint-call-data-record`
3. Compile the source code: `gcc -o output src/interoperatorbilling.c src/customerdataprocess.c src/server.c src/client.c src/login.c`
4. Run the executable: `./output`

## Usage
The project provides the following functions:
* Customer Billing: processes CDR records to generate customer bills
* Inter Operator Settlement: processes CDR records to settle accounts between operators

### API Examples
* Customer Billing: `customer_billing(cdr_record)`
* Inter Operator Settlement: `inter_operator_settlement(cdr_record)`

## Contributing
Contributions are welcome. To contribute, please:
1. Fork the repository
2. Create a new branch: `git checkout -b your-branch`
3. Make changes and commit: `git commit -m "your-commit-message"`
4. Push changes: `git push origin your-branch`
5. Create a pull request

## Licensing
The Sprint-Call-Data-Record project is licensed under the [MIT License](https://opensource.org/licenses/MIT).