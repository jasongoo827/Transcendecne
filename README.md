# ft_transcendence
> Creating a website that enables real-time multiplayer ping pong game

![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&badgeColor=010101)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![ElasticSearch](https://img.shields.io/badge/-ElasticSearch-005571?style=for-the-badge&logo=elasticsearch)

---

# Project Team Members
- Mkong : Backend
- Jgoo : Frontend
- Yakim : Backend, DevOps

---

# ⚙️How to Run
```bash
make #Accessible at https://127.0.0.1
```

> OAuth Login

![Login Video](../assets/transcendence_login.gif)

> Game

![Game Video](../assets/transcendence_game.gif)

> Profile

![Profile](../assets/transcendence_profile.png)

> 

# Project Layout
- `res`
    - `requirements`
		- `django`
			- Backend server image
		- `elasticsearch`, `filebeat`, `kibana`, `setup`
			- ELK images for log storage
		- `nginx`
			- Frontend image
		- `postgresql`
			- Database image
