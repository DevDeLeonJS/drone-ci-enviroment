# Configruar el host para que la url sea personalizada por cada proyecto
127.0.0.1 pruebas.stagin  <!-- la url que se pondria seria: http://pruebas.stagin  -->

# Creacion de la red interna de docker
docker network create proxy-network

# Primero levantar el proxy que estara en el purto 80 para redirecciones automaticas (una ve configurado el host de /etc/hosts) 
docker compose -f docker-compose.proxy.yml up 

# Levanat el conteendor de drone-ci con sus variables correspondientes
docker compose -f docker-compose.drone.yml

# Tener el proyecto y hacer las configuraciones de drone ci
....