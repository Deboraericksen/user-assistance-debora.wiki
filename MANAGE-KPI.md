# Overview 

Manage your own customized KPI directly in the interface or by importing a text file. 

* How to use ............................................1 
* Single vendor/tech KPIs........................2 
* Choose a network element.......................2 
* Create a new KPI...............................4
* Edit an existing KPI...........................6 
* Export a KPI...................................7 
* Delete a KPI...................................8 
* Special functions..............................8 
* Multivendor KPIs...............................8 
* Create multivendor KPIs........................9 
* NetChart standard formula .....................9 
* NetChart customized formula ...................9
* Edit/delete multivendor KPIs...................11 
* Formula ORACLE x MySQL ........................11 
* Create KPIs importing a text file .............12 
* Export KPIs....................................13 
* Common errors..................................14

# How to use

Log in to your NetChart account.

<img width="431" alt="image" src="https://user-images.githubusercontent.com/107328034/216983348-c2296ea4-1dac-4616-a771-155bf4c29668.png">

# Single vendor/tech KPIs 

Learn how to create KPI formulas for single vendor/tech. 

## Choose a network element 

Because KPI formulas are specific for each vendor/tech, the first thing you need to do is choose a 
network element from the desired vendor/tech. 
First, click on the **+** icon next to vendor/tech you want, in order to see the network elements  
available. Select a network element to create a KPI from the desired vendor/tech.

<img width="486" alt="image" src="https://user-images.githubusercontent.com/107328034/216986364-241e7aba-cd0e-4540-85a3-2c658479e4be.png">

Select **Custom** > **Manage** > **KPI**.

<img width="763" alt="image" src="https://user-images.githubusercontent.com/107328034/216986946-099c926c-fecc-4d55-9076-89fce9eeffdc.png">


## Create a new KPI

Set the KPI properties following the steps below:

<img width="760" alt="image" src="https://user-images.githubusercontent.com/107328034/216987046-97e050c9-3f89-4c38-a594-2e9a56c4391a.png">

**1 -** Select **New** to make sure all the fields are empty and ready to be filled.

**2 -** Define who can see the created KPI. Select **Public** to make it visible to anyone.

**3 -** Write the KPI ID. The ID is a short exclusive text to identify the KPI for the vendor/tech selected.  Ex.: **Ava_sr** could be the ID for an Availability success ratio KPI.

**NOTE:** Spaces will be replaced by **_** and other special characters will be removed.

**4 -** Write the KPI name. The name is a more descriptive text. Ex.: **Availability success ratio**.

**5 -** Choose **GOOD** if the bigger the value, the better, or **BAD** if the bigger the value, the worse.

**6 -** Write a threshold value for the KPI. Ex.: If you write 50, it means that the KPI should not cross 50.

** 7 -** Write the KPI Unit. It can be in percentage, number of attempts, seconds, etc.

** 8 -** Write the KPI category. Ex.: availability, accessibility, etc. 

{c:red}NOTE.{/c} Items 5, 6, 7 and 8 are optional.

After that, write an optional detailed description and any pertinent notes for the KPI in the correct fields. 

<img width="740" alt="image" src="https://user-images.githubusercontent.com/107328034/216998789-508d3335-2fba-4e06-8b6d-2df140fbfa79.png">

Continue filling in the KPI properties. 

* Under **Performance**, see the available tables of performance to the selected vendor/tech and choose the desired counter by dragging and dropping them in the **Counters** field. 

<img width="749" alt="image" src="https://user-images.githubusercontent.com/107328034/217001756-c7ec4020-ffd9-4d7b-a55f-9812c9b12d8a.png">






