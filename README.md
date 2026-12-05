# Iscale
## Version 0.0.0 (DEMO)
	- Basic Functionalitites
## Version 1.0.0 (Revised & Additional Feature)
	### Weigher Page
		+ Shift, Section, 
	### Admin Page
		+ Added Product export & batch upload
		- Removed Add & Update in product
		+ New transaction table header & Export Report
		- Removed supervisor in seaching transaction
		+ New setting page for shift schedule
## Version 1.2.1
	### Admin Page
		+ Fixed Shift logic
		+ Change Fontsize to larger
	### Operator Side
		+ Fix scale selection in Settings
		+ Fix auto capture logic
## Version 1.2.2
	### Admin Page
		+ Change the label of Product Code to Item Code #
		+ Change the label of Product Description to Item Display Name
		+ Fix misplace columns when Exporting Report
		+ Fix TextBlock Foreground
		+ Add Internal Reference in Product Table
	### Operator Page
		+ Fix case sensitive when product lookup
## Version 1.2.3 
	### Admin Page
		+ Add DeletedAt field in User and Product Table
		+ Preview Internal Reference of Item in Transaction Reports
		+ Fix Item Display Name MultiLine from Admin to Operator Page
	### Operator Page
		+ Improved weigh style indications if Success and Failed
		+ Change new failed sound (loud version)
	### Weigher Page
		+ Add Weighing Scale # and include this in Transaction Reports and UI's
## Version 1.2.4
	### Operator Page
		+ Remove Capture Sound
## Version 1.3.0
	### Operator and Admin Page 
		+ QA# Field Added
	### Operator Page
		+ Lower the capture time 
		+ Recovery Form
## Version 1.3.1
	### Operator Page
		+ Fix Bug: Disabled scale captured in Logout Modal and Finish Transaction
## Version 1.3.2
	### Operator Page
		+ Fix Bug: Clean Delete Note Field
		+ Change TransactionItem Model DateCreated to UTC and define DateCreatedString display Lcoal Time