# MONARC Dashboard functional specifications

> Draft version. Pending for approval

## A. Purpose & objectives
MONARC, enabling various sized organisms to do a risk assessment quickly thanks to its optimized method, must today extend its capabilities.
The different risk analysis done so far shows us that :
* The first iteration of the analysis cycle is often done by a consultant
* The risk analysis is then monitored by the firm's CISO

So it has been decided that the application shall today provide precise and meaningful information to these 2 different types of users through a dashboard.

In order to present value-added information, it is necessary to modify and add a few things in the data model in the first place. These modifications are detailed below in the part describing [backend specifications](#i-backend-specifications).
Then, the dashboard goal is to access specific data from the risk analysis and fulfill the following objectives :
* Provide a synthetic view of a risk analysis
* Be a decision-making support tool that provides specific guidance on what to do according to organization's strategy
* Highlight chronologically relevant information

The way to achieve these objectives are described in the [frontend specifications part](#ii-frontend-specifications).


## B. Functional specifications
### I. Backend specifications
For now, there are 2 main things that need to be added to MONARC's core in order to acquire :
* Meaningful way to track a risk analysis and compare its situation over time
* A means of assessing the cost of the measures and recommendations issued by the risk analysis expert

#### I.1) Scheduled job
An easy way to compare a single risk analysis with another would be through the use of snapshots since they reflect the state of a risk analysis at the exact moment at which it is done.
So our aim here is to get regular snapshots over time. An option should be added in the snapshot menu.

[[images/Backend_AutoSnapshot.gif]]

Here are the available options listed in the dropdown list which will be near a casual toggle button switch.

| Option | Description |
|---|---|
| Manual | When selected, no automatic snapshot is done. The user must be notified by having the toggle switch button on screen disabled |
| Default | By default, every year, an automatic snapshot must be done |
| Frequent | By selecting this option, a snapshot will be done every 6 months |

#### I.2) Model extend

Even if cost assessment is a complex task, it would be a great improvement in MONARC if the user had the chance to evaluate the cost of the measures and recommendations he makes.
Indeed, new fields have to be added in the model, especially concerning recommendations.
Although adding a financial dimension in the application is essential here, the main goal of this is to provide consistent cost scales in order to being able to compare the different cost among the advised measures.

Here are the fields that need to be added :

| Field name | Description
|---|---|
| Initial cost | Assess the initial investment needed by the measure |
| Maintenance cost | Assess the recurrent costs implied by the measure |
| Time | Evaluate the amount of time and work needed to apply the recommendation |
| Technical level | Estimate the skills and knowledge required |

Scales describing these fields must be present and editable as impact scales :

| Field | 1 | 2 | 3 |
|---|---|---|---|
|Initial cost| 0 € | < 10% turnover | > 10% turnover
|Maintenance cost| 0 € / year | < 10% turnover / year | > 10% turnover / year
| Time | < 2 Man-days | < 2 Man-Month | > 2 Man-Months
| Technical level | No specific skills | Affordable skills | Complex knowledge

### II. Frontend specifications

Frontend specifications are about how must the application compute the available data and present it to achieve our three objectives :
* Provide an overview of a risk analysis
* Offer decision-making support
* Bring out chronologic evolutions

---
#### II.1) Overview

In order to expose the general status of the selected analysis, the overview will provide the user 4 sub-views.

##### 11) Layout

The overview tab will then be composed of 4 same sized areas splitting the available space as follow :

[[images/Frontend_Overview_Layout_Components.PNG]]

3 of these areas must offer a drilldown view : one must always be able to have more precise information while deepening its browsing.
Indeed, in each of these 3 areas, multiple charts must be nested as layers.

[[images/Frontend_Overview_Layout_Drilldown.PNG]]

##### 12) Components
###### 12a. Risks
The first component of the overview tab is composed of 2 layered charts. Browsing freely between them is an essential feature.

<!---
| # |First layer : Information & operational risks distribution |
|---|---|
|1| Show how the number of risk is distributed among their type : either information risk or operational
|2| Choice between a bar or a pie chart
|3| Display relatives values (%) or absolutes
--->

| # |First layer : Risk distribution by asset |
|---|---|
|1| Show how many risk each asset present in the organism is affected by
|2| Presented as a bar chart
|3| Display relatives values (%) or absolutes
|4| Display as total (aggregated) or split on their risk level (weak/medium/strong)

| # |Second layer : Risk list associated to the previously selected asset |
|---|---|
|1| List all risks associated to one specific asset
|2| Clicking twice on a specific risk leads to its location directly in MONARC
|3| Sort by ascending or descending order on fields : Threat value, vulnerability value and impact upon confidentiality, integrity and availability criteria.

Representation of an element in the previously described list :

| LIST TITLE : Chosen_Asset + Confidentiality/Integrity/Available Chosen_Asset's Impact levels |
|---|

|#| Threat label | Threat value  | Vulnerability label | Vulnerability value | Confidentiality risk | Integrity risk | Availability risk
|---|---|---|---|---|---|---|---|
|1| Abuse of rights | 2 | No procedures for system install and configuration | 4 | 8 | 16 | 8

###### 12b. Threats
The second component of the synthetic view is meant to bring out the most broad threats. Being able to go back and forth between the different level of this component is necessary.

| # |First layer : Threat themes distribution  |
|---|---|
|1| Show the distribution of the threat theme
|2| Choice between a bar or a pie chart
|3| Display relatives values (%) or absolutes

| # |Second layer : Theme by asset  |
|---|---|
|1| Show the distribution of the selected threat theme by asset
|2| Choice between a bar or a pie chart
|3| Display relatives values (%) or absolutes

| # |Third layer : Threat list  |
|---|---|
|1| Show a list of threats affecting the previously selected asset
|2| Each line must be colored according to the risk level linked to the threat
|3| Sort by ascending or descending order on fields : max risk value associated and the risk set size

Representation of an element in the previously described list :

| LIST TITLE : Chosen_Threat_Theme > Chosen_Asset + Confidentiality/Integrity/Available Chosen_Asset's Impact levels |
|---|

|#| Threat label | Confidentiality | Integrity | Availability | Max risk value associated | Risk set size
|---|---|---|---|---|---|---|
|1| Corruption of data | No | Yes | No | 32 | 2

###### 12c. Vulnerabilities
The third component is all about the vulnerabilities that can be found in the risk analysis. This component is made out of 3 layers and as mentioned before, being able to easily move back and forth between the different layers.

| # |First layer : Vulnerabilities distribution  |
|---|---|
|1| Show the distribution of the main vulnerability type
|2| Choice between a bar or a pie chart
|3| Display relatives values (%) or absolutes

| # |Second layer : Vulnerabilities sub type distribution  |
|---|---|
|1| Show the distribution of the secondary vulnerability type
|2| Choice between a bar or a pie chart
|3| Display relatives values (%) or absolutes

| # |Third layer : Specific vulnerability list  |
|---|---|
|1| Show the list of the vulnerabilities affecting the organism and being part of the previously chosen vulnerability sub type
|2| Sort by ascending or descending order on fields : occurrences and max risk value associated

Representation of an element in the previously described list :

| LIST TITLE : Chosen_Vulnerability_Type > Chosen_Vulnerability_SubType |
|---|

|#| Vulnerability label | Occurrences | Max risk value associated
|---|---|---|---|
|1| Lack of a system hardening policy | 4 | 48


###### 12d. Cartography
This last component is designed to show to the user a graphic distribution of the risks, through a scatter plot.

| Axis | Label | Description |
|---|---|---|
| x | Likelihood | Discrete values given by the different values of **T**(hreat) x **V**(ulnerability) scales
| y | Impact | Discrete values given by the **I**(mpact) scale
| radius | Number of risks | According to the number of risk associated to the (I, T, V) triplet

These few options must be available along with the plot :

| Option | Description |
|---|---|
| Asset selection | Enable the user to choose among all the risk analysis assets plus a field selecting them all
| After/before treatment | Allow the user to see the different distributions based on the actual and residual risk value

> The after/before option must be illustrated by using two different colors to distinguish the risks seen from before and after being mitigated


---
#### II.2) Decision support
##### 21) Layout

[[images/Frontend_Decision_Support_Layout_Components.PNG]]

The decision support view must be composed of 2 areas splitting the available space at screen horizontally. It must be possible for the user to drag a delimiter between the two areas to cleanse the view.
The 2 areas will both display a list of textual elements. These elements should be highlighted when clicked the first time.

{IMG PLACEHOLDER : individual list}

##### 22) Components
###### 22a. Custom action plan
The first component of the decision support tab is a priority queue concerning the recommendations done by the risk assessor.
Indeed, one must have the ability to choose a strategy in a dropdown list and then be provided with different results. The available strategies are the following :
* Cost
* Time
* Quality
* Criticality
* Importance
* Likelihood

Each element of the list represents a measure which will be presented as following :

|#| Field1 | Field2 | Field3 | Field4 | Field5 |
|---|---|---|---|---|---|
|1| ExampleField1 | ExampleField2 | ExampleField3 | ExampleField4 | ExampleField5 |

About the different strategies that one must find in the dropdown list, they are described below :

| Strategy | Description | Score | Order
|---|---|---|---|
| Cost | Prioritize the cheapest measures | = 0.75 x initial cost + 0.25 x maintenance  | :arrow_up_small:
| Time | Put the recommendation that are the shortest to set up at the top of the queue | = time qualification  | :arrow_up_small:
| Quality | Prioritize the measures which decrease the most the overall vulnerability | = &Sigma; ( Vuln before - Vuln after ) for each risk assigned to the recommendation | :arrow_down_small:
| Criticality | Highlight the most spread measures among the organization's risks | = Number of risks mitigated  | :arrow_down_small:
| Importance | Put in order according to the criteria of importance of the risk assessor | = Measure's importance criteria | :arrow_down_small:
| Likelihood | Prioritize the measures that are related to the most likely risks | = &Sigma; ( Threat probability x Vulnerability qualification ) | :arrow_down_small:


###### 22b. Risk factors
The second part of the decision support tab is about highlight specific aspect of the risk analysis that might stayed unnoticed from the user otherwise.

> The application will only display the most significant risk among those shared by global assets

One must have to choose from a dropdown list one of the following options :
* Global risks
* Vulnerabilities
* Threats

Similarly to above, the application will give a score according to the chosen option and then list the results, which here will be different for each option.

Global risk element :

|#| Field1 | Field2 | Field3 | Field4 | Field5 |
|---|---|---|---|---|---|
|1| ExampleField1 | ExampleField2 | ExampleField3 | ExampleField4 | ExampleField5 |

Threat element :

|#| Field1 | Field2 | Field3 | Field4 | Field5 |
|---|---|---|---|---|---|
|1| ExampleField1 | ExampleField2 | ExampleField3 | ExampleField4 | ExampleField5 |

Vulnerability element :

|#| Field1 | Field2 | Field3 | Field4 | Field5 |
|---|---|---|---|---|---|
|1| ExampleField1 | ExampleField2 | ExampleField3 | ExampleField4 | ExampleField5 |

Here is how the score must be calculated for each option :

| Option | Description | Score | Order |
|---|---|---|---|
| Global risks | Show risks that might be more present than the UI let see | = number of asset which contain that risk | :arrow_down_small: |
| Threats | Highlight the most spread threats | = number of asset concerned by the threat | :arrow_down_small: |
| Vulnerabilities | Bring out the real weaknesses of the organization | = number of asset affected by the same vulnerability | :arrow_down_small: |

---
#### II.3) Perspective
##### 31) Layout
[[images/Frontend_Perspective_Layout_Components.PNG]]

This last view of the dashboard is meant to compare two snapshot of the risk analysis : the one currently in use and another one that one must be able to load through an upload field.

This perspective view will then be composed of one plot, in which different bar charts will be nested.
In fact, the user must be given a checkbox from which he could choose what chart is relevant to him and display it.

{IMG PLACEHOLDER : example of 1 chart}

##### 32) Components
###### 32a. Evolutions & tendencies
The main plot area should not label any axis since information presented are in different scales. Indeed, the values should be displayed directly on mouse hovering in a tooltip.
The values inside the checkbox should be filled with the following options :

| Value | Description |
|---|---|
| Aggregated Risks | Show the total risk number no matter their value |
| Split Risks | Show strong, medium and weak risks total number |
| Assets | Compare the number of assets present in the risk analysis |
| Applied recommendations | Bring out number of applied recommendations |
| Risk mean | Put in perspective the overall risk value for both risk analysis |

> Aggregated and split options shall be exclusive

---
