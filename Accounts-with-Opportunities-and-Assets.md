Migrate Accounts with Opportunities and Assets. Make sure you edit the JSON with your external ids from Accounts with Opportunities and Assets objects.

	Edit the mappings/AccountwithAssetsAndOppties_hierarchical.json with your object's external Id API name, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateAccountsHierarchical" pl datamigrator-module