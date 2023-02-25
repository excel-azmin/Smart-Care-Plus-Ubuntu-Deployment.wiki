# Restore Database

* Download Database from [Here](https://github.com/excelbd/IHM-TUSO-PRODUCTION-SETUP/raw/main/TUSO.bak)
* Login to your portainer
* Click Primary

![image](https://user-images.githubusercontent.com/92359442/200754629-d30cb74b-ae0a-4af8-be7d-354c1c4a7d25.png)

* Go to `Volumes`
* Search with `ihm-tuso_tuso_data` > `browse` > `data` > `Click Upload Icon`

![image](https://user-images.githubusercontent.com/92359442/200761458-0051091a-0868-45a7-a7a6-00662fc6c2e9.png)

* Select the Database `path` and restore 

* Connect your `Database` with `SSMS` If You Don't Have [Download & Install](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16)

 - **Server name:** `Your Server IP`,`1433`
 - **Login:** `sa`
 - **Password:** `Excel-ASP@2022`
* Restore the `TUSO.bak` file which you have already Downloaded in your Local Machine. 

# Reference Images To Restore Database

![image](https://user-images.githubusercontent.com/56581075/201509658-be1fee68-d21f-466e-bfee-890e16b4d740.png)

**If You Get Any Error Just Follow the Reference Bellow Image**

![image](https://user-images.githubusercontent.com/56581075/201509795-7187fba8-cb0b-4fba-85d5-d45663ef70fb.png)

* Log into your application `tuso.example.com`

# Login Credential 

* Username : `Admin`
* Password : `12345678`

![image](https://user-images.githubusercontent.com/92359442/200759612-224dc384-0a59-477c-8924-bf7ef409a811.png)

# Wow! Congratulations!! you have done everything successfully.