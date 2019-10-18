# Requerimientos del sistema

- [Requerimientos Hardware y Entorno]
(https://docs.okd.io/latest/install/prerequisites.html)
- [Prerequisitos de Hosts](https://docs.okd.io/latest/install/host_preparation.html)

# Creación de VMs del Cluster

## Asunciones

- NOMBRE CLUSTER: lab
- DNS WILDCARD: *.lab-openshif.localdomain.ar
- FQDN:
  - MAESTROS: lab-openshift-master[1:X].localdomain.ar
  - INFRA: lab-openshift-infra[1:X].localdomain.ar
  - WORKERS: lab-openshift-nodo[1:X].localdomain.ar
  - LOAD BALANCER: lab-openshift-lb.localdomain.ar
  - SERVIDOR NFS: lab-openshift-nfs.localdomain.ar
- HOST EJECUTOR DE ANSIBLE: lab-openshift-master1.localdomain.ar

## Creación de las Máquinas Virtuales

Para la creación de las maquinas virtuales se utiliza **Centos7.X**, en la cual ya se han configurado e instalado los pasos de [Requerimientos del sistema](# Requerimientos del sistema).

1. Crear las VMs lab-openshift-master[1:X].localdomain.ar
1. Crear las VMs lab-openshift-infra[1:X].localdomain.ar 
1. Crear las VMs lab-openshift-nodo[1:X].localdomain.ar
1. Crear la VM lab-openshift-lb.localdomain.ar
1. **[Opcionalmente]** Crear la VM lab-openshift-nfs.localdomain.ar. **Si el servidor NFS estará alojado en una VM independiente**.

## Configuración inicial de las Máquinas Virtuales

### Almacenamiento

Agregar un disco virtual de al menos 20GB para ser utilizado por docker [Referencia](https://docs.okd.io/latest/install/host_preparation.html#configuring-docker-storage).

### IP y HOSTNAME

En cada una de las VMs creadas en la sección anterior, configurar la ip de la misma.
En cada una de las VMs creadas en la sección anterior, configurar el hostname en [FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name).
>```bash
>   user@server:~$hostnamectl set-hostname <FQDN_VM>
>```

Verificar a tráves del comando que la salida sea el nombre completo registrado en DNS:
>```bash
>user@server:~$hostname
>lab-openshift-master1.localdomain.ar
>user@server:~$
>```

### Claves SSH

Configurar las claves cruzadas ssh del usuario **ocp** entre todos los nodos del cluster. 

Loguearse en el primer maestro del cluster y ejecutar:

>```bash
>root@master1:~$su - ocp
>ocp@master1:~$for i in "<CSV_NODOS_CLUSTER>";do ssh-copy-id -i ~/.ssh/id_rsa ocp@$i ;done
>```

### Satellite y Repos

En cada una de las VMs registrar en satellite.

En cada una de las VMs configurar el canal de EPEL.

>```bash
>root@server:~$yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
>```

### Configuración de PROXY

**En cada una de las VMs verificar la configuración de proxy.**

**Si existe algún error en esta configuración surgirán problemas en la instalación y/o funcionamiento**. 

Asegurarse que el archivo /etc/environment solo contiene las siguientes lineas.

Verificar que no este ninguna de estas variables en /etc/bashrc, en caso afirmativo eliminarlas

>```bash
> HTTP_PROXY="http://vip-proxy-srv-ka.localdomain.ar:8080"
> HTTPS_PROXY="http://vip-proxy-srv-ka.localdomain.ar:8080"
> NO_PROXY=".cluster.local,.svc,localhost,127.0.0.1,172.30.0.1,10.128.0.0/24,0.0.0.0,<ip_subred_cluster/mascara>,.localdomain.ar,<.wildcard_cluster>,<lista_ips_todos_nodos_cluster>,<lista_nombres_todos_miembros_cluster>"
> http_proxy="http://vip-proxy-srv-ka.localdomain.ar:8080"
> https_proxy="http://vip-proxy-srv-ka.localdomain.ar:8080"
> no_proxy=".cluster.local,.svc,localhost,127.0.0.1,172.30.0.1,10.128.0.0/24,0.0.0.0,<ip_subred_cluster/mascara>,.localdomain.ar,<.wildcard_cluster>,<lista_ips_todos_nodos_cluster>,<lista_nombres_todos_miembros_cluster>"
>```

### Instalación de Docker

En cada una de las VMs **Excepto en el NFS y el Balanceador** instalar docker.
>```bash
> root@server:~$yum install -y docker-1.13.1
>```

En cada una de las VMs **Excepto en el NFS y el Balanceador** configurar el storage de docker.

**Remplazar /dev/vdb por el disco agregado en el apartado Almacenamiento**

- Colocar el siguiente contenido de archivo en /etc/sysconfig/docker-storage-setup.

    >```
    >STORAGE_DRIVER=overlay2
    >DEVS=/dev/vdb
    >CONTAINER_ROOT_LV_NAME=dockerlv
    >CONTAINER_ROOT_LV_SIZE=100%FREE
    >CONTAINER_ROOT_LV_MOUNT_PATH=/var/lib/docker
    >VG=dockervg
    ```

- Asegurarse de limpiar el disco. 

    >```bash
    >root@server:~$wipefs -a /dev/vdb
    >```

- Actualizar la configuracion de storage de docker.

    >```bash
    >root@server:~$docker-storage-setup
    >```

En cada una de las VMs **Excepto en el NFS y el Balanceador** configurar el proxy de docker.

>```bash
>root@server:~$cat /etc/bashrc >> /etc/sysconfig/docker
>```

En cada una de las VMs **Excepto en el NFS y el Balanceador** configurar las opciones de logging de docker.

Verificar que las siguientes lineas se encuentran en el archivo /etc/sysconfig/docker.

>```
>OPTIONS='--insecure-registry=172.30.0.0/16 --selinux-enabled --log-opt max-size=1M -- log-opt max-file=30'
>```

# Instalación del Cluster

## Configuración de ansible y otras dependencias

En el host que se utilizará para ejecutar la receta de instalación se debe instalar ansible y sus dependencias.

   >```bash
   >   root@master1-okd-laboratorio.localdomain.ar:~$yum -y --enablerepo=epel install ansible pyOpenSSL python-passlib.noarch java-1.8.0-openjdk-headless
   >```

En el resto de los host instalar la jre de openjdk.

   >```bash
   >   root@server:~$yum -y --enablerepo=epel install java-1.8.0-openjdk-headless
   >```

## Download de la receta

1. En el host de ejecución de ansible descargar la receta de instalación de okd.
   
   >```bash
   >root@master1:~$su - ocp
   >ocp@master1:~$cd /home/ocp
   >ocp@master1:~$git clone https://github.com/openshift/openshift-ansible
   >ocp@master1:~$cd openshift-ansible
   >ocp@master1:~$git checkout release-3.11
   >```

En el host de ejecución de ansible descargar el archivo de inventario correspondiente a los datos de instalación del Cluster desde el [Repositorio](https://dgsiaf-gitlab.localdomain.ar/tecnologia/okd-iac). 

Copiar del branch nombre_cluster el archivo inventario/nombre_cluster-originpaas.yml en el host de ejecución de ansible carpeta de destino /home/ocp/openshift-ansible/inventory/nombre_cluster-originpaas.yml

## Ejecución de la receta

Ejecutar prerequisites.yml

  >```bash
  >root@master1:~$su - ocp
  >root@master1:~$cd /home/ocp/openshift-ansible
  >root@master1:~$ansible-playbook -i inventory/<nombre_cluster>.yml playbooks/prerequisites.yml
  >```

Ejecutar deploy.yml.

  >```bash
  >root@master1:~$su - ocp
  >root@master1:~$cd /home/ocp/openshift-ansible
  >root@master1:~$ansible-playbook -i inventory/<nombre_cluster>.yml playbooks/deploy.yml -e openshift_logging_install_logging=false
  >```

# Tareas de Post Instalación

## Usuario cluster-admin

Agregar al usuario cluster-admin como administrador del cluster.

>```bash
>oc login -u system:admin
>oc adm policy add-cluster-role-to-user cluster-admin cluster-admin
>```

Verificar el correcto acceso a la [Consola](https://okd.<nombre_cluster>-originpaas.meconar:8443/)

## Configuración del Balanceador de Carga

Acceder al balanceador y agregar el balanceo para las apps en el archivo de configuracion de haproxy **/etc/haproxy/haproxy.cfg**. Cambiando los valores de ip_infraX.

>```bash
>frontend  atomic-openshift-apps-https
>    bind *:443
>    default_backend atomic-openshift-apps-https
>    mode tcp
>    option tcplog

>backend atomic-openshift-apps-https
>    balance source
>    mode tcp
>    server      infra0 <ip_infra1>:443 check
>    server      infra1 <ip_infra2>:443 check
>    server      infra2 <ip_infra3>:443 check
>frontend  atomic-openshift-apps-http
>    bind *:80
>    default_backend atomic-openshift-apps-http
>    mode tcp
>    option tcplog
>
>backend atomic-openshift-apps-http
>    balance source
>    mode tcp
>    server      infra0 <ip_infra1>:80 check
>    server      infra1 <ip_infra2>:80 check
>    server      infra2 <ip_infra3>:80 check

Configurar accesos de firewall. NFS, 80 y 443.

>```bash
>firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="0.0.0.0/0" >port protocol="tcp" port="80" accept' --permanent
>firewall-cmd --zone=public --add-rich-rule='rule family="ipv4" source address="0.0.0.0/0" >port protocol="tcp" port="443" accept' --permanent
>firewall-cmd --add-service=nfs --zone=internal --permanent
>firewall-cmd --add-service=mountd --zone=internal --permanent
>firewall-cmd --add-service=rpc-bind --zone=internal --permanent
>firewall-cmd --add-service=nfs --zone=public --permanent
>firewall-cmd --add-service=mountd --zone=public --permanent
>firewall-cmd --add-service=rpc-bind --zone=public --permanent
>firewall-cmd --reload
>```


## Sincronización de Grupos

Descargar el archivo de configuración de sincronización de grupos desde el [Repositorio](https://dgsiaf-gitlab.localdomain.ar/tecnologia/okd-iac) carpeta post-install/group_ad_config.yml a /home/ocp/openshift-ansible/group_ad_config.yml.

>```bash
>oc adm groups sync --sync-config=/home/ocp/openshift-ansible/group_ad_config.yml --confirm
>```

## Deshabilitar creación de proyectos

Deshabilitar la posibilidad de crear proyectos en la plataforma a todos lo usuarios excepto administradores.
[Referencia](https://docs.openshift.com/container-platform/3.11/admin_guide/managing_projects.html#disabling-self-provisioning)

>```bash
>oc patch clusterrolebinding.rbac self-provisioners -p '{"subjects": null}'
>oc patch clusterrolebinding.rbac self-provisioners -p '{"metadata": { "annotations": { "rbac.authorization.kubernetes.io/autoupdate": "false" } } }'
>```

## Post install Métricas

Loguearse en la consola web de administración del cluster, navegar a:

**Cluster Console -> Storage -> Persistent Volume Claim -> Projects,all projects**

Seleccionar la solapa "Pending" e ir creando los PVs que va pidiendo. 

**No crear todos juntos, crearlos a medida que los va pidiendo la instalación, es muy importante respetar el orden**.

Para la creación de los PV descargar desde el [Repositorio](https://dgsiaf-gitlab.localdomain.ar/tecnologia/okd-iac/) los siguientes archivos de la carpeta post-install del branch correspondiente al cluster a la carpeta /home/ocp/openshift-ansible/pv_monitoring/.
  - alertmanager_main_db0.yml
  - alertmanager_main_db1.yml
  - alertmanager_main_db2.yml
  - prometheus_k8s_db0.yml
  - prometheus_k8s_db1.yml

Crear los PV a través del siguiente comando:


```bash
   oc create -f /home/ocp/openshift-ansible/pv_monitoring/nombre_pv.yml
```

**Respetando el orden de los "Pending" PVC**

### Instalación de Logging

Para la creación del PV descargar desde el [Repositorio](https://dgsiaf-gitlab.localdomain.ar/tecnologia/okd-iac/) los siguientes archivos de la carpeta post-install del branch correspondiente al cluster a la carpeta /home/ocp/openshift-ansible/pv_logging/.
  - logging.yml

Crear el PV a través del siguiente comando:

```bash
oc create -f /home/ocp/openshift-ansible/pv_logging/logging.yaml
```

Instalar logging.

```bash
ansible-playbook -i inventory/<nombre_cluster>.yml playbooks/openshift-logging/config.yml
```


**CORREGIR EL DEPLOYMENT DE ANSIBLE SERVICE BROKER**
CAMBIAR EL TAG DEL DEPLOYMENT asb DEL PROYECTO openshift-ansible-service-broker remplazando docker.io/ansibleplaybookbundle/origin-ansible-service-broker:v3.11.0 por docker.io/ansibleplaybookbundle/origin-ansible-service-broker:v3.11**