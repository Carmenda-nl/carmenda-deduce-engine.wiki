
# 2. Prerequisites

### Pre-requisites for Running the Carmenda Pseudonymized Tool

Before you can run the **Carmenda Pseudonymized Tool** on your own machine using the Docker image from the public Docker Hub repository, you need to ensure the following pre-requisites are met:

## **System**
1. **Docker Installed**:  
   Make sure Docker desktop is installed on your machine. Docker is available for all major operating systems (Windows, macOS, Linux). You can download Docker from the [official Docker website](https://www.docker.com/products/docker-desktop).

2. **Sufficient System Resources**:  
   The tool runs **Apache Spark** in the background for efficient processing, which requires a machine with sufficient resources. Minimum requirements include:
   - 4 CPU cores
   - 8 GB of RAM
   - 20 GB of available disk space (depending on the size of the datasets you plan to process)

3. **Public Access to Docker Hub**:  
   Since the Docker image is hosted on a public repository, no Docker Hub account or login is necessary. However, you will need an internet connection to pull the image.

##  **Dataset**:  
4. **File Format**:  
   - The input file must be in **CSV format** and must be named: 'input.csv'.

6. **File Structure and Column Names**:  
   - The CSV file should have the following structure with the specified column names:

     |-- Cliëntnaam: string (nullable = true)  
     |-- Tijdstip: string (nullable = true)  
     |-- Zorgverlener: string (nullable = true)  
     |-- Rapport: string (nullable = true)

     **Note**: This structure is required **for now** but may change in future versions of the tool. Be sure to stay updated on new releases.

---

## Example CSV Structure:

| Cliëntnaam      | Tijdstip       | Zorgverlener  | Rapport                                  |
| --------------- | -------------- | ------------- | ---------------------------------------- |
| Jan de Vries    | 2024-10-17 14:30:29 | Marieke Jansen | De cliënt had een afspraak vandaag.      |
| Petra van Dijk  | 2024-10-17 15:00:00 | Tom de Groot  | Er werd een huisbezoek afgelegd.         |
| Henk de Boer    | 2024-10-17 16:15:45 | Anna Vermeulen | Er werd gesproken over medicatieaanpassingen. |

---
   - The CSV file should contain a column with the textual data you wish to pseudonymize.
   - Ensure the column headers are clearly defined, especially for the column that contains the text data.

6. **Supported Language**:  
   - The text must be in **Dutch**.


By ensuring these pre-requisites are in place, you will be ready to use the **Carmenda Pseudonymized Tool** for securely processing Dutch textual data.

[Previous: Introduction](Introduction) | [Next: Pulling the Docker Image](Pulling‐the‐Docker‐Image)
    