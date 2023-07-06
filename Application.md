Ce projet a pour but d'implémenter un pipeline d'intégration continue et de conteneuriser l'application à l'aide de Docker. 

# Mise en place

1. Cloner le répertoire : 
 git clone https://github.com/LOG680-gr02-eq11/oxygen-cs-gr02-eq11.git

2. Pour build une image de l'application : 
docker build -t oxygen-app 

3. Pour lancer l'application dans le container et lier le port 80 du container au port 8080 : 
docker run -p --rm 8080:80 --name container-oxygen-app oxygen-app