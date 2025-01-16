# Cheatsheet adresses IPs

| Machine (interface) | VLAN      | Adresse IP     | Gateway        |
|----------------|----------------|----------------|----------------|
| hyp-stu-241 (vmbr0) | / | 172.16.0.24 | 172.16.0.1 |
| hyp-stu-241 (san) | / | 10.250.2.24 | / |
| hyp-stu-241 (migration) | / | 10.250.24.24 | / |
| hyp-stu-242 (vmbr0) | / | 172.16.0.224 | 172.16.0.1 |
| hyp-stu-241 (san) | / | 10.250.2.224 | / |
| hyp-stu-241 (migration) | / | 10.250.24.224 | / |
| fwn-stu-243 (vtnet0) | / | 172.31.90.224 | 172.31.90.254 |
| fwn-stu-243 (vtnet1.241) | 241 | 10.24.1.254 | / |
| fwn-stu-243 (vtnet1.242) | 242 | 10.24.2.254 | / |
| fwn-stu-243 (vtnet1.243) | 243 | 10.24.3.254 | / |
| fwn-stu-243 (vtnet1.244) | 244 | 10.24.4.254 | / |
| fwn-stu-243 (vtnet2) | / | 172.31.90.124 | / |
| VM1 (lan) | 241 | 10.24.1.1 | 10.24.1.254 |
| VM2 (lan) | 241 | 10.24.1.2 | 10.24.1.254 |
| WIN-SERVER (lan) | 242 | 10.24.2.1 | 10.24.2.254 |
| WIN-CLIENT (lan) | 243 | 10.24.3.1 | 10.24.3.254 |
| MONITORING (lan) | 244 | 10.24.4.1 | 10.24.4.254 |

# Hyperviseurs professeurs

Url : [https://hyp-02.lssystem.be/#v1:0:=node%2Fhyp-02:4:::::::](https://hyp-02.lssystem.be/#v1:0:=node%2Fhyp-02:4:::::::)

Informations de connexion : 

![Capture d'écran 2025-01-16 181153](https://github.com/user-attachments/assets/2e47c776-da63-49b5-a975-f37b6013b27b)

Permet d'accéder à : 
- Hyperviseur "hyp-stu-241"
- Hyperviseur "hyp-stu-242"
- Firewall "fwn-stu-243"

# Hyperviseurs "hyp-stu-241" / "hyp-stu-242"

Url : [https://172.16.0.24:8006](https://172.16.0.24:8006) / [https://172.16.0.224:8006](https://172.16.0.224:8006)

Informations de connexion : 

![Capture d'écran 2025-01-16 182018](https://github.com/user-attachments/assets/e96cc5b8-78c8-4838-a0cb-6d505012abb5)

# Firewall "fwn-stu-243"

Url : [https://172.16.0.124](https://172.16.0.124)

Informations de connexion : 

![Capture d'écran 2025-01-16 182324](https://github.com/user-attachments/assets/3f2bb4f2-e454-4b61-8a75-4ef226ca3860)