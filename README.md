# oracle-ansible

Instalar el servidor de base de datos Oracle Database 21c mediante Ansible.

## Prerrequisitos

Oracle Linux 8.10 no trae una versión moderna de Python por defecto, hay que instalarla a mano antes de poder lanzar el
playbook:

```shell
dnf install python3.12 python3.12-pip

update-alternatives  --config python
update-alternatives  --config python3
```

## Instalación

Construir el contenedor:

```shell
make build
```

Aplicar el playbook:

```shell
make apply
```
