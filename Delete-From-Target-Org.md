Delete a simple object's records

	Edit the object-mappings/Simple_mapping.json with your object API name, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.Delete"

Delete multiple object's records in a single run

	Edit the object-mappings as referenced in DeleteAll.java with your object API names, save

	mvn exec:java -Dexec.mainClass="migrator.module.client.DeleteAll" pl datamigrator-module