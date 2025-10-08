# AIMS-Rwanda Working Directory Generator

A Python-based automation tool that creates organized directory structures for students and courses at the African Institute for Mathematical Sciences (AIMS-Rwanda).

![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Input File Format](#input-file-format)
- [Example](#example)
- [Testing](#testing)
- [Contributors](#contributors)
- [License](#license)

## 🎯 About

The AIMS-Rwanda Working Directory Generator automates the creation of student workspace directories for academic cohorts. Instead of manually creating hundreds of folders, this tool reads CSV files containing student and course information and generates a complete hierarchical directory structure in seconds.

This project was developed as part of our Python Programming Course Assessment at AIMS-Rwanda to solve the recurring challenge of organizing digital workspaces for students across multiple courses.

## ✨ Features

- **Automated Directory Creation**: Creates complete workspace structures from CSV input files
- **International Name Support**: Handles names with accents, hyphens, apostrophes, and other special characters
- **Encoding Flexibility**: Automatically detects and handles both UTF-8 and Latin-1 file encodings
- **Safety Features**: Never overwrites existing directories or files
- **Error Handling**: Comprehensive validation with clear, actionable error messages
- **User-Friendly Interface**: Simple prompts with progress indicators and summary reports
- **Zero Dependencies**: Uses only Python standard library - no external packages required
- **Cross-Platform**: Works on Windows, macOS, and Linux

## 🚀 Getting Started

### Prerequisites

- Jupyter Notebook installed on your system
- Two CSV files: one for courses and one for students

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/aims-directory-generator.git
cd aims-directory-generator
```

2. No additional installation needed! The program uses only Python standard libraries.

## 💻 Usage

1. Prepare your CSV input files (see [Input File Format](#input-file-format) below)

2. Open Jupyter Notebook (or Google Colab) and navigate to the folder containing the notebook.

3. Open directory Working-directory-Generator-Project.

4. Run each cell sequentially

5. Follow the prompts:
   - Enter the course list CSV filename
   - Enter the student list CSV filename

6. The program will create the directory structure and display a summary report

7. Choose whether to run again with different files or exit

## 📁 Input File Format

### Course List CSV (`courses.csv`)

Simple single-column format with one course per line:

```
MPS
ICL
PPS
PP
Neiral Network
Statistical Inference
```

### Student List CSV (`students.csv`)

Two-column format: `LastName,FirstName`

```
Doe,John
Smith,Jane
García-López,María
O'Brien,Patrick
Adebayo,Mary
```

**Note**: The program handles special characters automatically, converting them to filesystem-safe names.

## 📂 Example

### Input Files

**courses.csv:**
```
MPS
ICL
PPS
```

**students.csv:**
```
Doe,John
Smith,Jane
```

### Generated Structure

```
AIMS-Rwanda-Workspace/
├── Doe_John/
│   ├── MPS/
│   │   └── README.txt
│   ├── ICL/
│   │   └── README.txt
│   └── PPS/
│       └── README.txt
└── Smith_Jane/
    ├── MPS/
    │   └── README.txt
    ├── ICL/
    │   └── README.txt
    └── PPS/
        └── README.txt
```

### Sample Output

```
============================================================
AIMS-Rwanda Working Directory Generator
============================================================

Enter the course list CSV file name:  courses.csv
Enter the student list CSV file name:  students.csv

Created main directory: AIMS-Rwanda-Workspace

Creating student directories...
  Created: Doe_John
  Created: Smith_Jane

============================================================
SUMMARY
============================================================
Student folders created: 2
Course subfolders created: 6
README.txt files created: 6

Directory structure generation completed successfully!
============================================================
```

## 🧪 Testing

The program has been tested with:

- ✅ Standard ASCII names
- ✅ Names with accented characters (á, é, í, ó, ú, ñ, etc.)
- ✅ Names with hyphens and apostrophes
- ✅ Multiple encoding formats (UTF-8 and Latin-1)
- ✅ Large datasets (50+ students, 10+ courses)
- ✅ Edge cases (empty files, missing files, malformed data)
- ✅ Idempotency (running multiple times on same data)

### Running Tests

To test the program yourself:

1. Create sample CSV files with various types of names
2. Run the program and verify the directory structure
3. Run the program again with the same files to verify it skips existing directories
4. Add a test file to one of the directories and run again to verify data safety

## 👥 Contributors

This project was developed by:

- **Peter KAYODE**
- **Honorine MUJAWAYEZU**
- **Daniel OBUA**
- **Jean Claude MANIRIHO** 


## 🙏 Acknowledgments

- African Institute for Mathematical Sciences (AIMS-Rwanda) for providing the project context
- All students who tested the program and provided feedback

## 📞 Contact

For questions, suggestions, or issues, please:
- Open an issue on GitHub
- Contact the contributors directly
- Email: [peterkayode618@gmail.com]

## 🔮 Future Enhancements

Potential improvements for future versions:

- Graphical User Interface (GUI)
- Excel file support in addition to CSV
- Customizable README.txt templates
- Integration with institutional databases
- Batch processing for multiple cohorts
- Configuration file support
- Logging functionality

---

**Made with ❤️ at AIMS-Rwanda**
