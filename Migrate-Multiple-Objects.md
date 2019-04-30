Migrate multiple object's in a single run

	Edit the object-mappings as referenced in MigrateAll.java with your object API names, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.MigrateAll" -pl datamigrator-module