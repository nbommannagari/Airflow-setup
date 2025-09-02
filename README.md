# Airflow for Beginners: 
## Build Amazon books ETL Job

## Run the below commands

### **⚡ Get Started**

```bash
# 1. Create a virtual environment
python3 -m venv venv

# 2. Activate the virtual environment
source venv/bin/activate

# 3. Start all services
Go to : https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html
Find the Fetching docker-compose.yml file section and run the below commands

curl -LfO 'https://airflow.apache.org/docs/apache-airflow/3.0.6/docker-compose.yaml'

mkdir -p ./dags ./logs ./plugins ./config
echo -e "AIRFLOW_UID=$(id -u)" > .env

AIRFLOW_UID=50000

# 4. To initialize airflow.cfg with default values before launching the airflow service, run below

docker compose run airflow-cli airflow config list

# 5. run database migrations and create the first user account. To do this, run.
docker compose up airflow-init

# 6. (Optional) To change the port number from 8080 to 8086
Change the port number 8080 to 8086 in docker-compose.yml and airflow.cfg file under config folder.

# 7. Running Airflow
docker compose up 



Add below code in yaml file

services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    volumes:
      - postgres-db-volume:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "airflow"]
      interval: 10s
      retries: 5
      start_period: 5s
    restart: always
    ports:
      - "5432:5432"

  pgadmin:
    container_name: pgadmin4_container2
    image: dpage/pgadmin4
    restart: always
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@admin.com
      PGADMIN_DEFAULT_PASSWORD: root
    ports:
      - "5051:80"

```

### To login to the pgadmin go to http://localhost:5051/browser and login with admin@admin.com/root

### After logging in create a server named: ps_db
### run docker container ls and find the entry point container id of the Image postgres:13 and run docker inspect <container ID>. Find the ip address and add it in the server creation process in pgadmin portal. Give username and password as airflow and airflow.
## or use postgres in the place of host so that next time when docker starts ip address chagnes so the name of the service 'postgres' from docker-compose file needs to be given.

