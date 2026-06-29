\# Partial Inheritance Distribution System



Partial Inheritance Distribution System is a Python-based expert system that helps determine partial inheritance distribution cases using rule-based reasoning.



The system asks the user a sequence of questions about the deceased person and the available heirs, then applies predefined expert rules to return the suitable inheritance distribution result.



\## Project Idea



The main idea of this project is to represent inheritance distribution knowledge using an expert system approach.



Instead of manually searching through many inheritance cases, the system guides the user through questions such as:



\* Gender of the deceased

\* Marital status

\* Existence of husband or wife

\* Existence of sons or daughters

\* Number of daughters

\* Existence of father or mother



Based on the answers, the system matches the case with predefined rules and displays the corresponding inheritance distribution.



\## How the System Works



The system follows a rule-based flow:



1\. The user enters the deceased person's data.

2\. The system asks questions depending on the previous answers.

3\. The expert system engine applies matching rules.

4\. The system displays the inheritance distribution result.

5\. If a case is not fully covered, the system may indicate that the knowledge base needs to be updated.



\## Main Features



\* Interactive command-line expert system

\* Rule-based inheritance distribution logic

\* Handles male and female deceased cases

\* Handles married and unmarried cases

\* Considers husband, wife, sons, daughters, father, and mother

\* Uses predefined inheritance distribution rules

\* Includes decision tree diagrams and screenshots for documentation



\## Example Outputs



\### Example 1



Input case:



\* Deceased: female

\* Married: no

\* Parents: both parents alive



Output:



```text

Mother gets 1/3, Father inherits rest

```



\### Example 2



Input case:



\* Deceased: female

\* Married: yes

\* Husband exists: yes

\* Children: girls only

\* Number of girls: more than one

\* Parents: neither



Output:



```text

Husband gets 1/4, Girls get 2/3

```



\### Example 3



Input case:



\* Deceased: male

\* Married: yes

\* Wife exists: yes

\* Children: boy only

\* Parent alive: mother only



Output:



```text

Wife gets 1/8, Mother gets 1/6, the rest is equally distributed to sons

```



\## Technologies Used



\* Python

\* Experta

\* Rule-Based Expert System

\* Decision Tree Logic



\## Project Structure



```text

partial-inheritance-distribution-system/

├── partial\_inheritance\_expert\_system.py

├── requirements.txt

├── README.md

├── decision tree final.drawio.pdf

├── Untitled Diagram.drawio (1).pdf

├── Screenshot (365).png

├── Screenshot (366).png

└── Screenshot (367).png

```



\## Installation



Install the required Python package:



```bash

pip install -r requirements.txt

```



If you are using Google Colab or an older Python environment, you may need to install Experta manually:



```bash

pip install experta

```



\## Running the Project



Run the system using:



```bash

python partial\_inheritance\_expert\_system.py

```



Then answer the questions shown in the terminal.



\## Required Inputs



The system may ask for values such as:



```text

male / female

yes / no

boy and girls / girls only / boy only / none

more / one

father only / mother only / both parents alive / neither

```



The entered answers should match the expected options to get the correct result.



\## Notes



\* This project is developed for academic and educational purposes.

\* The system is based on predefined rules and decision logic.

\* It does not cover every possible inheritance case.

\* The results should not be considered an official legal or religious ruling.

\* For real inheritance cases, a qualified legal or religious authority should be consulted.



\## Project Status



This project is a partial inheritance distribution expert system implemented using Python and Experta.



