# Overview 

Manage your own customized KPI directly in the interface or by importing a text file. 

* [How to use](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI/_edit#how-to-use)
* [Single vendor/tech KPIs](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI/_edit#single-vendortech-kpis)
* [Choose a network element](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#choose-a-network-element)
* [Create a new KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#create-a-new-kpi)
* [Edit an existing KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#edit-an-existing-kpi)
* [Export a KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#export-a-kpi)
* [Delete a KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#delete-a-kpi)
* [Special functions](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#special-functions)
* [Multivendor KPIs](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#multivendor-kpis)
* [Create multivendor KPIs](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#create-multivendor-kpis)
* [NetChart standard formula](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#netchart-standard-formula)
* [NetChart customized formula](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#netchart-customized-formula)
* [Edit/delete multivendor KPIs](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#editdelete-multivendor-kpis)
* [Formula Oracle X MySQL](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#formula-oracle-x-mysql)
* [Create KPIs importing a text file](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#create-kpis-importing-a-text-file) 
* [Export KPIs](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#export-kpis)
* [Common errors](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI#common-errors)

## How to use

Log in to your NetChart account.

<img width="431" alt="image" src="https://user-images.githubusercontent.com/107328034/216983348-c2296ea4-1dac-4616-a771-155bf4c29668.png">

### Single vendor/tech KPIs 

Learn how to create KPI formulas for single vendor/tech. 

#### Choose a network element 

Because KPI formulas are specific for each vendor/tech, the first thing you need to do is choose a 
network element from the desired vendor/tech. 
First, click on the **+** icon next to vendor/tech you want, in order to see the network elements  
available. Select a network element to create a KPI from the desired vendor/tech.

<img width="486" alt="image" src="https://user-images.githubusercontent.com/107328034/216986364-241e7aba-cd0e-4540-85a3-2c658479e4be.png">

Select **Custom** > **Manage** > **KPI**.

<img width="763" alt="image" src="https://user-images.githubusercontent.com/107328034/216986946-099c926c-fecc-4d55-9076-89fce9eeffdc.png">


#### Create a new KPI

Set the KPI properties following the steps below:

<img width="760" alt="image" src="https://user-images.githubusercontent.com/107328034/216987046-97e050c9-3f89-4c38-a594-2e9a56c4391a.png">

**1 -** Select **New** to make sure all the fields are empty and ready to be filled.

**2 -** Define who can see the created KPI. Select **Public** to make it visible to anyone.

**3 -** Write the KPI ID. The ID is a short exclusive text to identify the KPI for the vendor/tech selected.  Ex.: **Ava_sr** could be the ID for an Availability success ratio KPI.

**NOTE:** Spaces will be replaced by **_** and other special characters will be removed.

**4 -** Write the KPI name. The name is a more descriptive text. Ex.: **Availability success ratio**.

**5 -** Choose **GOOD** if the bigger the value, the better, or **BAD** if the bigger the value, the worse.

**6 -** Write a threshold value for the KPI. Ex.: If you write 50, it means that the KPI should not cross 50.

**7 -** Write the KPI Unit. It can be in percentage, number of attempts, seconds, etc.

**8 -** Write the KPI category. Ex.: availability, accessibility, etc. 

**NOTE:** Items 5, 6, 7 and 8 are optional.

After that, write an optional detailed description and any pertinent notes for the KPI in the correct fields. 

<img width="740" alt="image" src="https://user-images.githubusercontent.com/107328034/216998789-508d3335-2fba-4e06-8b6d-2df140fbfa79.png">

Continue filling in the KPI properties. 

* Under **Performance**, see the available tables of performance to the selected vendor/tech and choose the desired counter by dragging and dropping them in the **Counters** field. 

<img width="749" alt="image" src="https://user-images.githubusercontent.com/107328034/217001756-c7ec4020-ffd9-4d7b-a55f-9812c9b12d8a.png">

* In the **Counters** field, write/edit the KPI formula in line.  

* Inside the **Tables** field, write the performance table related to the formula with an alias (as a, b, etc). 

* In the **Where Restriction** field, write the conditional statement, in case you want to restrict the results based on any counter. 

* Check the **Formula contains subKPIs** box if it contains other KPIs (i.e.: (rnc_727a + rnc_183c)/2). 

<img width="755" alt="image" src="https://user-images.githubusercontent.com/107328034/217077446-fdb4b778-f9bd-47cf-905a-32bfd1cc1e83.png">

**NOTE:** Normally the KPI Formula is a SUM or AVG (average) of a few counters. If counters from more than one table are used, it is necessary to put an alias of the table in front of each counter. (i.e.: a.counter1; qos.counter2.) In this case, the alias should be also present in the statistic table description. 

Select **Save** to finish the creation of the KPI.

<img width="756" alt="image" src="https://user-images.githubusercontent.com/107328034/217077677-1fc69974-eb06-4cff-b337-03ae699f22ad.png">

#### Edit an existing KPI 

Edit the properties of an existing KPI by following the steps below: 

<img width="759" alt="image" src="https://user-images.githubusercontent.com/107328034/217077718-fed6b73f-1faf-4561-8e87-bea0ce042095.png">

**1 -** Select the desired visibility. Choose **PUB** to filter for public KPIs available, **ALL** to filter for all KPIs, or a user’s name for private KPIs.  

**2 -** Choose the desired KPI. 

**3 -** Select **Load**.  

**4 -** Edit the desired properties in their corresponding fields.  

**5 -** Select **Save** to apply the changes made. 

#### Export a KPI 

Select **Export** to export the currently selected KPI into a text file (TXT).

<img width="759" alt="image" src="https://user-images.githubusercontent.com/107328034/217078420-15dcebb2-61da-47d4-bd8c-b3d8c99011a9.png">

#### Delete a KPI 

After choosing the KPI you want to delete, select **Load** and then, **Delete**. Select **OK** to confirm the action or **Cancel** to give up on the action.

<img width="755" alt="image" src="https://user-images.githubusercontent.com/107328034/217078634-9a64fcd5-60a9-489e-a65b-5fee616e0e6d.png">

#### Special functions

You can use the following functions when editing your formula: 

<img width="748" alt="image" src="https://user-images.githubusercontent.com/107328034/217078775-bc099221-3b65-4e25-905f-2aeb7a5d154a.png">

**Example:** sum (RSSI_to_mW(tableAlias.the_counter)) – returns the sum of all values for the element in mW.

## Multivendor KPIs 

 Learn how to create Multivendor KPIs. 

### Create multivendor KPIs 

There are two types of formula for processing Multivendor KPIs: the standard one and the customized one.

#### NetChart standard formula 

Multivendor standard KPIs are the ones that share the same KPI_ID in two or more vendors/techs.
This means that if you want to analyze the availability KPIs for Ericsson and Huawei, you must create both KPIs with the same name for each vendor.

The data sum in Multivendor is not direct, that is, the system does not take each column value and sum it.  

First of all, NetChart breaks each KPI from each tech into numerator and denominator. This happens because each vendor has its own formula to calculate the KPI and different ways to show this data.  

Then, the system sums all the numerators and all the denominators. Only after that, it makes the division: numerator sum/denominator sum. This is the formula that gives the final value of the KPI for the tech. 

#### NetChart customized formula

This feature allows for the creation of a Multivendor formula that combines Multivendor standard KPIs.   

First, select a Multivendor region.

<img width="528" alt="image" src="https://user-images.githubusercontent.com/107328034/217079571-5d558e38-714f-446c-bd5c-b9346954fa34.png">

After that, proceed with the creation of the Multivendor KPIs.

This process follows the same steps as the ones for the creation of Standard KPIs. To view the step by step, refer to the [Create a new KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI/_edit#create-a-new-kpi) section.

For the formula, notice that the **Performance** field is empty. This is because there are no Multivendor counters.

Make sure to check the **Formula contains subKPIs** box when creating the formula combining the Multivendor standard KPI IDs.

<img width="767" alt="image" src="https://user-images.githubusercontent.com/107328034/217082624-ca48b0c1-657d-4c08-9ea5-dc0cbf2a902f.png">

Since the **Tables** and **Where Restriction** fields are used only for single vendor/tech counters, they must not be filled in when creating Multivendor KPI formulas. 

## Edit/delete multivendor KPIs 

The editing and exclusion of Multivendor KPIs follow the same procedures from the Single vendor/tech ones. To obtain more information on how to edit or delete KPIs, refer to the [Edit an existing KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI/_edit#edit-an-existing-kpi)  and [Delete a KPI](https://github.com/Deboraericksen/user-assistance-debora/wiki/MANAGE-KPI/_edit#delete-a-kpi) sections.

## Formula Oracle x MySQL

NetChart uses the database MySQL, so some KPI formulas need to be converted from the Oracle database. Almost all functions have the same syntax, such as SUM, AVG, MAX, MIN, POW, ROUND, but there are some differences like NVL, DECODE, etc. Therefore, sometimes, adaptations are necessary.  

See an example of where this adaptation was necessary. Observe that the formulas are exactly the same. 

Original formula: 

**nvl(decode(sum(NBR_OF_RLS),0,NULL, round(10*log(10,( SUM( (0.001 * power( 10, ( (-10+(AVE_TRX_FOR_RL_IN_CELL/2 ) )/10) ) ) * (NBR_OF_RLS) ) /SUM(NBR_OF_RLS ) ) /0.001 ) ,2) ),0)** 

**nvl(x,y) –** Oracle function that substitutes result of formula with y if x = null. 

It must be removed because NetChart will return the result as 0 in cases where the KPI value is null. 

Removing **nvl** part from KPI: 

**decode(sum(NBR_OF_RLS),0,NULL, round(10*log(10,( SUM( (0.001 * power( 10, ( (-10+(AVE_TRX_FOR_RL_IN_CELL/2 ) )/10) ) ) * (NBR_OF_RLS) ) /SUM(NBR_OF_RLS ) ) /0.001 ) ,2) )** 

**decode(x, y, z, w)** – Oracle function. If **x=y** result is **z**, otherwise result is **w**. The purpose here is to check if **NBR_OF_RLS** is zero. If yes, formula result is null, otherwise result is round ( … ). 

It can be removed, because in MySQL, this part is not needed. 

**round(10*log(10,( SUM( (0.001 * power( 10, ( (-10+(AVE_TRX_FOR_RL_IN_CELL/2 ) )/10) ) ) * (NBR_OF_RLS) ) /SUM(NBR_OF_RLS ) ) /0.001 ) ,2)**

The round, log, SUM and power functions have the same syntax in MySQL as in Oracle, so the formula above can be used as it is. 

It’s exactly the same as in NetChart (the only difference is that NetChart formula is using table alias **t33**): 

**round( 10*log(10, ( SUM( (0.001*power( 10,( (-10+(t33.AVE_TRX_FOR_RL_IN_CELL/2 ) )/10 ) ) ) * (t33.NBR_OF_RLS) ) /SUM( t33.NBR_OF_RLS ) ) /0.001 ) ,2)**


## Create KPIs importing a text file 

To create one or more KPIs by importing a text file,
 

* Choose the vendor/tech and the network element. 
* Select **Custom** > **Import** > **KPIs**

<img width="775" alt="image" src="https://user-images.githubusercontent.com/107328034/217084138-949069bc-9cb7-4ded-91c6-ba546fed89d6.png">

Follow the steps below to continue with the process.

<img width="756" alt="image" src="https://user-images.githubusercontent.com/107328034/217084208-9bab41d2-f950-4673-9307-047d38e60c49.png">

**1 –** Click here to download the Import KPIs template.  

Fill in the template with the information of the KPIs to be created/updated, separating each one per line in the spreadsheet. You can download the .TXT template file, edit the KPIs in an EXCEL spreadsheet, save it as TXT file and upload it. 

**2 –** Check this box to replace the KPI if it already exists. 

**3 –** Check this box to include the KPI as private. 

**4 –** Select **Choose File** to import the KPI file. 

**5 –** Select **Go** to create the KPIs.

## Export KPIs

To export the KPIs available on NetChart by importing a text file, you need to: 

* Choose the vendor/tech and network element.  
* Click on **Custom** > **Export** > **KPIs**

<img width="764" alt="image" src="https://user-images.githubusercontent.com/107328034/217084817-eefa40be-96de-4afb-b7bb-9cda363aa3c8.png">

The displayed KPIs are loaded according to the selected network element in the treeview.

<img width="755" alt="image" src="https://user-images.githubusercontent.com/107328034/217085039-d2e56cd8-2152-44e9-8e87-a0144b92cab1.png">

**1 –** Select the KPIs. 

**NOTE:** Hold ‘Ctrl’ to select multiple KPIs. 

**2 –** Press Enter on your keyboard to move the KPIs to the Selected KPIs field. 

**3 –** Select Go to export the KPIs.

## Common errors
 

* **Missed alias:** Make sure that all counters have table alias if it’s used.
* **Missed aggregation:** Make sure that there is a function to aggregate counters (SUM, AVG, MIN, MAX). 
* **Missed Sub KPIs checkbox:** Make sure that the **Formula contains subKPIs** checkbox is selected when there are other KPIs present in the formula. 
 