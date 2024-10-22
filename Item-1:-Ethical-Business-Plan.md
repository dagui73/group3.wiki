# 1. Ethical Business Plan

>Business plans will have the components of Company Name (1.A), Long-Term Vision Statement (1.B) as well as a discussion of Strategy (1.C.1 and 1.C.2) but may not typically include a discussion of ethics and how potential ethical impacts/issues/pitfalls that the company in the pursuit of its vision may encounter. You are going to create an "Ethical Business Plan" which does address ethical issues (see items 1.C.3 and 1.C.4 below). Item1's GitHub wiki page should include all of the following named sections and subsections (please keep these section/sub-section names exactly to facilitate peer reviewing).(please keep these section/sub-section names exactly to facilitate peer reviewing).

## 1.A. Company Name
Orange

## 1.B. Long-Term Vision Statement
### 1.B.1. Goals
Our goal is to provide users with an accessible way to manage their health data. We will do this by helping users collect their own medical data  via a smartwatch that tracks their health data. We also want to make it easier for users to provide their health data to their primary care doctor so that they can get faster and more accurate diagnoses from them.

### 1.B.2. Idea Origination
The idea originated as some of our group members have been wanting to workout a bit more and be more active overall. For this reason we all decided that a smartwatch would be a great tool to help us reach our fitness and health goals.

### 1.B.3. Purpose/Values/Mission
At Orange, it is our mission to empower people to reach their health and fitness goals in a practical way while making it more fun and more accessible. We understand that health data is sensitive information and for this reason we hold privacy as our number 1 company value. We believe that users should be in charge of their own data and for this reason all collected data is stored on the smartwatch itself or on the user's own phone until the user decides they want to share it with their healthcare provider. 

### 1.B.4. Key Questions
1. What engages our passions?
* We want individuals to live a healthy life. We want the wellness of our community to create a healthier community.
2. How do we protect our user's data?
* We will never sell any data. We sell "healthware" devices, not people's information.
* Data will be encrypted on the device using SHA-256 and the encrypted data will be stored in NV-Flash or similar media.
* The locality of the data matters. We believe that maintaining a strict policy of keeping data as local as possible will mitigate any widespread data breaches. 

## 1.C. Strategy with Ethical Impacts AND Ethical Safeguards
> for the next 3 to 5 years you will create a list of OKRs w/ metrics AND also evaluate each in terms of potential ethical impacts/issues. You should have a minimum of 3 ORKs

### 1.C.1. OKRs
> key milestones/checkpoints described by OKRs ([read here about OKRS w/ Examples (http://borg.csueastbay.edu/~grewe/CS230/Mat/Lectures/Entrepreneur/Entrepreneur.html)) as it relates to the tech product/service your company will offer.

| OKR | Title | Description |
| --- | ----- | ----------- |
| 1   | Protect Customer Data | We will protect our customer's data. To achieve this, we will encrypt user data and implement policy to ensure the data is kept as local as possible. |
| 2   | Design Smartwatch | We will create a smartwatch that will allow users to track vital health and fitness data and share it with their primary care doctor only when they want to. The smartwatch will collect data with an array of sensors and communicate that data to the user’s phone where the data will be stored. Once the data is on the user’s phone they will be able to share specific data with their primary care provider. We will stand out from the competition as a privacy focused wearable. This will be a challenge since we also intend to allow users to share their health data with their primary care doctor. However, we believe privacy is not just making it so users' data can't be shared but rather allowing them the freedom of choosing who to share it with. |
| 3   |       |             |

### 1.C.2. Metrics
> how to measure success metrics/measurables on EACH of your OKRs for your company.[ Read here about OKRs and Examples](http://borg.csueastbay.edu/~grewe/CS230/Mat/Lectures/Entrepreneur/Entrepreneur.html) -- note Later in Item 4 you will describe experiments you will create to measure the success of your OKRs. It is important to have metrics for each OKR as this helps to functionalize and define what you mean by your OKR and can also help you develop your ideas for C.3 and C.4 below. Your metrics must be explicit. For example, you can NOT say just "customer acceptance". What does this mean? How will you measure this? A better metric would be "customer acceptance measured as the average score from a customer satisfaction survey (range 0% to 100%).

| OKR | Title | Metrics |
| --- | ----- | ------- |
| 1   | Protect Customer Data | Real world metrics: detect if our customer data is found on the internet.<br>Statistics from a bug bounty program: pay a third party to report vulnerabilities.<br>Information from a security audit: pay a specialist to asses the security of our system. |
| 2   | Design Smartwatch | 1. Complete user research with at least 500 participants 50 of who should be professionals in the healthcare industry to gather insights on desired features and privacy concerns. Since our smartwatch is intended for individuals of all demographics, there should also be diversity in age groups and races to ensure a quality product for our future customers.<br>2. We will design and create a prototype for the smartwatch by incorporating user feedback from our user research that meets at least 80% of the key features.<br> 3. We will then have the smartwatch tested by at least 500 users, 50 of whom should be healthcare professionals and we should achieve at least and 85% satisfaction score. Satisfaction score will be measured by a short survey asking participants how satisfied they are with the smartwatch. Any feedback given at this stage about features that aren't accessible to certain demographics with be placed as a high priority to work on for another prototype.|
| 3   |       |         |

### 1.C.3. Ethical Impact(s)/Issue(s)
> For each OKR discuss the ethical impact/issues that can arise related to this outcome for your entrepreneur startup. Example: you are developing technology to monitor at-home stroke patients and you are using cameras and machine learning to monitor the patient's facial changes. EX1: One potential OKR would be to achieve 99% accuracy with the machine learning model. What are the ethical impacts -one would be that the data collected was too narrow or simple to achieve higher accuracy. For instance, the data may be biased and only taken from young subjects. This is unethical as it could mean in use that older subjects will not have the same accuracy as what is reported. EX2:Another OKR could be to have 80% user acceptance based on the average score of a user survey given to 100 customers. This could be interpreted as having the potential ethical issue of not collecting enough customer data or again some kind of bias in the selected customers (say customers with technical backgrounds that are comfortable with using technical systems) which could lead to skewed metric data

| OKR | Title | Ethical Impact(s)/Issue(s) |
| --- | ----- | ------- |
| 1   | Protect Customer Data | 1. User Privacy: Keep sensitive information private<br>2. Data Security: Protect private information from leaks<br>3. Information Misuse: Access to private information poses risk of it being misused |
| 2   | Design Smart Watch | 1. Risk of uniform subject sample for user research and testing phase. This would be unethical as it could make our product inaccessible to demographics with certain skin tones or of certain ages.<br>2. Risk of participants agreeing to testing they are uncomfortable with. This would be unethical as subjects should know exactly what they are consenting to when participating in testing.<br>3. Risk of a conflict of interest as user research may involve some sort of compensation to participants which may cause them to not be as forthcoming about their opinion of the prototype made.   |
| 3   |       |         |

### 1.C.4. Ethical Safeguards
> For each OKR and its Ethical Impact(s)/Issue(s) you are to develop safeguards on how to avoid or reduce the ethical impacts. EX1: Following the example given in D.3 one way to safeguard against inadequate data collection would be to require a minimum number of data samples from every demographic (in this case age, you could set up age brackets of every 10 years and require a minimum of 1000 samples for each age bracket). EX2:In this example (user acceptance), again a larger number of customers and specifying a distribution of customers based on technical savvy (and other demographics) could be performed to alleviate reporting skewed metrics(you should go into detail about how this distribution is formed).

| OKR | Title | Ethical Safeguards |
| --- | ----- | ------- |
| 1   | Protect Customer Data | 1. Encrypt Data<br>2. Maximize Data Locality |
| 2   | Design Smartwatch | 1. Minimize bias in data collection by performing user research and testing smartwatch on individuals of different races and age groups.<br>2. Be completely honest and forthcoming as to what the test subject is testing and why during the testing phase so they can make an informed decision. Additionally test subject may opt out of testing at any time for any reason what so ever.<br>3. Informing participants and test subjects that their opinion is important to us and that any negative or positive opinion or feedback they may have of our product will not impact their eligibility or amount of the compensation for their participation.|
| 3   |       |         |