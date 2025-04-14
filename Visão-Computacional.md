# Contorno girafa
![image](https://github.com/user-attachments/assets/7e839e95-dc8c-437f-9359-4ca5cee202e9)
![image](https://github.com/user-attachments/assets/087a91e6-bbce-416a-9017-ef350b5267af)


# Contorno avião
![image](https://github.com/user-attachments/assets/094b3647-760d-4b2d-8474-e669fb55b826)
![image](https://github.com/user-attachments/assets/ba401cf5-6195-44c7-b92a-00927acb7f42)

# Contorno satélite
![image](https://github.com/user-attachments/assets/672873c2-5b90-40fb-a0c2-6a029c04d5e3)
![image](https://github.com/user-attachments/assets/64f5bbf3-1264-4fdd-9545-5a582ac8de78)

# Explicação de cada passo do processo
* Carrega e converte a imagem para RGB e escala de cinza.

* Aplica threshold para destacar regiões escuras.

* Usa morfologia (fechamento + abertura) para limpar ruídos.

* Aplica blur para suavizar detalhes pequenos.

* Detecta bordas com Canny (menos sensível).

* Encontra contornos e filtra os pequenos.

* Desenha os contornos sobre a imagem original.

* Exibe todas as etapas com matplotlib.

