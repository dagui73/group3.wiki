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

### 1.C.1 OKR 1
#### 1.C.1.1 OKR 1 Description
One objective is to protect our user’s data. Even if our company is not a healthcare provider in the traditional sense, and therefore may or may not be beholden to HIPAA regulations, health and medical information is important data that should be protected from unauthorized access.
There are two primary stakeholders: the user, and his or her medical provider if desired. The user is the obvious stakeholder. The Orange Peel will empower anyone to collect their own information about their body safely and securely. While using Orange Peel, the device should collect sensitive information and store it as encrypted data. If the user decides to share this information with his or her health provider, the health provider becomes another stakeholder. Encryption is intended to prevent unauthorized access.
There is a possible third stakeholder. To facilitate encryption, a third party entity may need to act as an authority for issuing and signing certificates. It may be our company, or a separate entity. This really comes down to specific implementation, but ideally I think it would be best if the user would be able to manage security completely on the device or through a companion application. If the user is able to manage this and the device is capable of operating completely standalone, the device will continue to function even if the company ceases to exist.

#### 1.C.1.2 OKR 1 Metrics
[TODO: Identify quantifiable data]
Real world metrics: detect if our customer data is found on the internet.
Statistics from a bug bounty program: pay a third party to report vulnerabilities.
Information from a security audit: pay a specialist to asses the security of our system.

#### 1.C.1.3 OKR 1 Ethical Impact(s)/Issue(s)
[TODO: remove ordered list, add risk table]

1. User Privacy: Keep sensitive information private
2. Data Security: Protect private information from leaks
3. Information Misuse: Access to private information poses risk of it being misused

The ethical issues that our company may encounter are user privacy, data security, and possible misuse of information. Privacy is a concern because if the information is public, anyone may be able to access the information and gain knowledge about our users such as habits and medical conditions. The security of the data is also important because data breaches could make data that is intended to be private available to individuals or organizations that are not authorized to access the data. If the data is not private and secure, it may be misused. One possible misuse of user data is insurance companies using information about individuals to deny insurance to or increase payments of people who experience health issues. Another misuse is 
A real-world case involving a similar situation is when MyFitnessPal was hacked in 2018. MyFitnessPal is an app designed to track fitness and nutrition. According to Under Armour, the parent company, an investigation found “that the affected information included usernames, email addresses, and hashed passwords” and “that approximately 150 million user accounts were affected” [1]. Although their investigation suggests that only credentials were accessed, the changing nature of what is stored in computer systems and how they are used may result in detailed and specific information about users being leaked.

#### 1.C.1.4 OKR 1 Ethical Safeguards
We intend to protect our user’s data by keeping data encrypted and as local as possible. All data should be stored locally on the device itself or collected on a device of the user's choosing, such as a smartphone. Orange Peel will issue a decryption key and allow the data to be transferred to an authenticated device belonging to the medical staff. The locality of the information should provide some insulation to attack by keeping it out of databases that have a large attack interface. Additionally, the encryption of the data should prevent the data from being easily used in the event that it is accessed by an unauthorized party.

### 1.C.2 OKR 2
#### 1.C.2.1 OKR 2 Description
We will create a smartwatch that will allow users to track vital health and fitness data and share it with their primary care doctor only when they want to. The smartwatch will collect data with an array of sensors and communicate that data to the user’s phone where the data will be stored. Once the data is on the user’s phone they will be able to share specific data with their primary care provider. We will stand out from the competition as a privacy focused wearable. This will be a challenge since we also intend to allow users to share their health data with their primary care doctor. However, we believe privacy is not just making it so users' data can't be shared but rather allowing them the freedom of choosing who to share it with.	
1. Complete user research with at least 500 participants 50 of who should be professionals in the healthcare industry to gather insights on desired features and privacy concerns. Since our smartwatch is intended for individuals of all demographics, there should also be diversity in age groups and races to ensure a quality product for our future customers.
2. We will design and create a prototype for the smartwatch by incorporating user feedback from our user research that meets at least 80% of the key features.
3. We will then have the smartwatch tested by at least 500 users, 50 of whom should be healthcare professionals and we should achieve at least and 85% satisfaction score. Satisfaction score will be measured by a short survey asking participants how satisfied they are with the smartwatch. Any feedback given at this stage about features that aren't accessible to certain demographics with be placed as a high priority to work on for another prototype.

#### 1.C.2.2 OKR 2 Metrics
1. Complete user research with at least 500 participants 50 of who should be professionals in the healthcare industry to gather insights on desired features and privacy concerns. Since our smartwatch is intended for individuals of all demographics, there should also be diversity in age groups and races to ensure a quality product for our future customers.
2. We will design and create a prototype for the smartwatch by incorporating user feedback from our user research that meets at least 80% of the key features.
3. We will then have the smartwatch tested by at least 500 users, 50 of whom should be healthcare professionals and we should achieve at least and 85% satisfaction score. Satisfaction score will be measured by a short survey asking participants how satisfied they are with the smartwatch. Any feedback given at this stage about features that aren't accessible to certain demographics with be placed as a high priority to work on for another prototype.

#### 1.C.2.3 OKR 2 Ethical Impact(s)/Issue(s)
[TODO: Risk Table]
1. Risk of uniform subject sample for user research and testing phase. This would be unethical as it could make our product inaccessible to demographics with certain skin tones or of certain ages.
2. Risk of participants agreeing to testing they are uncomfortable with. This would be unethical as subjects should know exactly what they are consenting to when participating in testing.
3. Risk of a conflict of interest as user research may involve some sort of compensation to participants which may cause them to not be as forthcoming about their opinion of the prototype made.

#### 1.C.2.4 OKR 2 Ethical Safeguards
1. Minimize bias in data collection by performing user research and testing smartwatch on individuals of different races and age groups.
2. Be completely honest and forthcoming as to what the test subject is testing and why during the testing phase so they can make an informed decision. Additionally test subject may opt out of testing at any time for any reason what so ever.
3. Informing participants and test subjects that their opinion is important to us and that any negative or positive opinion or feedback they may have of our product will not impact their eligibility or amount of the compensation for their participation.

### 1.C.3 OKR 3
#### 1.C.3.1 OKR 3 Description
One of our main objectives is to provide the user with accurate and reliable health data. Besides protection of personal information, the smartwatch's primary function is still to assist the user in tracking their health information. Since health information is extremely important to both the user and the healthcare providers who need the data for their jobs, there's no room for inaccurate data.
There are three stakeholders. The first one is the user who owns the smartwatch, and the second is their chosen healthcare provider who may receive the health data if the user allows it. The smartwatch needs to be able to track up to date and accurate health information to ensure maximum accuracy and properly educated decisions from the user and their healthcare provider. The third stakeholder is Orange, the company that manufactures and sells the smartwatches and maintains their services. Orange is also responsible for ensuring the products are properly functioning as intended.

#### 1.C.3.2 OKR 3 Metrics
[TODO]

#### 1.C.3.3 OKR 3 Ethical Impact(s)/Issue(s)
A major issue the company could face is feeding the user and healthcare provider with inaccurate health information. These issues could either raise alarm where there is none, or fail to indicate a real problem that arises, impacting the well being of the user. If the smartwatches are unable to assist with health tracking the way they're meant to, the product will have failed to deliver on its promises. This failure will lead to a loss of reputation, increased negative reviews, decreased user satisfaction, and overall a drop in sales.
A recently updated study shows that similar products tend to read inaccurate information from its users. "Wearable devices have as much as 20% error when measuring heart rate, and caloric expenditure measurements can be off by as much as 100%."

#### 1.C.3.4 OKR 3 Ethical Safeguards
In order to reduce the risks that come with the Orange smartwatch, there should be some safeguards in place. One could be a warning to every user that the device can't gather health data with total accuracy and should not be trusted by the user or healthcare provider, as well as list functions that may not be fully reliable. Another way to reduce the possible inaccuracies is to include a mandatory calibration on first use so every device can be more personalized to users.

### 1.C.4 OKR 4
#### 1.C.4.1 OKR 4 Description
#### 1.C.4.2 OKR 4 Metrics
#### 1.C.4.3 OKR 4 Ethical Impact(s)/Issue(s)
#### 1.C.4.4 OKR 4 Ethical Safeguards

### 1.C.X OKR X General Format
#### 1.C.X.1 OKR X Description

#### 1.C.X.2 OKR X Metrics
> how to measure success metrics/measurables on EACH of your OKRs for your company.[ Read here about OKRs and Examples](http://borg.csueastbay.edu/~grewe/CS230/Mat/Lectures/Entrepreneur/Entrepreneur.html) -- note Later in Item 4 you will describe experiments you will create to measure the success of your OKRs. It is important to have metrics for each OKR as this helps to functionalize and define what you mean by your OKR and can also help you develop your ideas for C.3 and C.4 below. Your metrics must be explicit. For example, you can NOT say just "customer acceptance". What does this mean? How will you measure this? A better metric would be "customer acceptance measured as the average score from a customer satisfaction survey (range 0% to 100%).

#### 1.C.X.3 OKR X Ethical Impact(s)/Issue(s)
> For each OKR discuss the ethical impact/issues that can arise related to this outcome for your entrepreneur startup. Example: you are developing technology to monitor at-home stroke patients and you are using cameras and machine learning to monitor the patient's facial changes. EX1: One potential OKR would be to achieve 99% accuracy with the machine learning model. What are the ethical impacts -one would be that the data collected was too narrow or simple to achieve higher accuracy. For instance, the data may be biased and only taken from young subjects. This is unethical as it could mean in use that older subjects will not have the same accuracy as what is reported. EX2:Another OKR could be to have 80% user acceptance based on the average score of a user survey given to 100 customers. This could be interpreted as having the potential ethical issue of not collecting enough customer data or again some kind of bias in the selected customers (say customers with technical backgrounds that are comfortable with using technical systems) which could lead to skewed metric data

#### 1.C.X.4 OKR X Ethical Safeguards
> For each OKR and its Ethical Impact(s)/Issue(s) you are to develop safeguards on how to avoid or reduce the ethical impacts. EX1: Following the example given in D.3 one way to safeguard against inadequate data collection would be to require a minimum number of data samples from every demographic (in this case age, you could set up age brackets of every 10 years and require a minimum of 1000 samples for each age bracket). EX2:In this example (user acceptance), again a larger number of customers and specifying a distribution of customers based on technical savvy (and other demographics) could be performed to alleviate reporting skewed metrics(you should go into detail about how this distribution is formed).

> key milestones/checkpoints described by OKRs ([read here about OKRS w/ Examples (http://borg.csueastbay.edu/~grewe/CS230/Mat/Lectures/Entrepreneur/Entrepreneur.html)) as it relates to the tech product/service your company will offer.