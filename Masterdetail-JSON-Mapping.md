Migrate object's with masterdetail relationships

	Edit the object-mappings/AccountwithAssetsAndOppties.json with your object API names, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateAccounts" -pl datamigrator-module