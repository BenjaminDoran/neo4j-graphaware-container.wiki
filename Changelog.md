# Version 1.0
* Moved from using a conf file volume to configuring neo4j container with environment variables in `docker-compose.yml`. This will be more reliable because the neo4j container actually modifies the conf file.
* Updated plugin jars to 3.3.1 versions.
* Added setting to make the containers name consistent.

