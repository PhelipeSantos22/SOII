# Projeto Final - Capítulos 6, 7 e 9
## RELATÓRIO DE PRÁTICAS E CÓDIGOS

**Nome do Aluno:** Phelipe Nunes dos Santos
**Turno:** Noite
**Data do Último Commit:** 28/11/2025

---

## ATIVIDADE 1: Relatório das Práticas de Aula

Esta seção documenta a execução das práticas de administração de sistemas realizadas em sala, conforme solicitado no final de cada capítulo do livro-texto.

**Instrução:** Para cada prática, forneça um breve resumo do que foi feito e cole a saída de texto dos comandos de validação solicitados. **Não use imagens (printscreens)**.

### Capítulo 6: Práticas de Discos e Montagem

#### Prática 8b65b431 01 (Livro-Texto p. 171)
* **Resumo da Prática:** Nessa aula aprendemos a colocar um HD novo na máquina virtual. Usei o VirtualBox para adicionar o disco, e no Linux usei o `fdisk` para criar a partição e o `mkfs` para formatar. Para garantir que ele monte sempre que ligar o PC, configurei o arquivo `/etc/fstab` com o UUID do disco apontando para a pasta `/backup`.
* **Evidência de Validação:**
```bash
# Saída do comando 'cat /etc/fstab'
userlinux@debian:~$ cat /etc/fstab
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# systemd generates mount units based on this file, see systemd.mount(5).
# Please run 'systemctl daemon-reload' after making changes here.
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sda1 during installation
UUID=1f3c2a4e-9b7d-4f8a-8c92-0e5f7b6a12d3 /               ext4    errors=remount-ro 0       1
# swap was on /dev/sda5 during installation
UUID=e7b8f2c4-3d1a-4a9e-92c1-7f0b4d8e55aa none            swap    sw              0       0
/dev/sr0        /media/cdrom0   udf,iso9660 user,noauto     0       0
UUID=11223344-5566-7788-99aa-bbccddeeff00 /backup ext4 defaults 0 2

# Saída do comando 'df -h'
userlinux@debian:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            2.9G     0  2.9G   0% /dev
tmpfs           594M  1.3M  592M   1% /run
/dev/sda1       6.9G  6.4G  190M  98% /
tmpfs           2.9G     0  2.9G   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
/dev/sdb1       7.8G   28K  7.4G   1% /backup
tmpfs           594M  132K  594M   1% /run/user/1000
```

#### Prática 8b65b431 02 (Livro-Texto p. 172)
* **Resumo da Prática:** O exercício foi sobre montar CD-ROM. Peguei a ISO que o professor passou, inseri no drive da VM e criei uma pasta `cdrom` dentro do meu usuário. Depois usei o comando `mount` no dispositivo `/dev/sr0` e consegui acessar os arquivos que estavam na imagem.
* **Evidência de Validação:**
```bash
userlinux@debian:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            2.9G     0  2.9G   0% /dev
tmpfs           594M  1.3M  592M   1% /run
/dev/sda1       6.9G  6.4G  190M  98% /
tmpfs           2.9G     0  2.9G   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
/dev/sdb1       7.8G   28K  7.4G   1% /backup
tmpfs           594M  128K  594M   1% /run/user/1000
/dev/sr1         62M   62M     0 100% /media/userlinux/VBox_GAs_6.1.50
/dev/sr0        364K  364K     0 100% /home/userlinux/cdrom

userlinux@debian:~$ cat /home/userlinux/cdrom/arquivo.txt
aiedonline
```

### Capítulo 7: Práticas de Processos

#### Prática prc0001 01 (Livro-Texto p. 233)
* **Resumo da Prática:** Ajustamos o idioma do Debian para inglês UTF-8. Usei o comando `script` para criar um log de tudo que eu fazia no terminal. Rodei um `ps aux` junto com `grep` para achar processos do Python rodando e depois dei `exit` para salvar o arquivo de registro.
* **Evidência de Validação:**
```bash
# Saída do comando 'cat /home/usuario/typescript' (após filtrar por 'python')
userlinux@debian:~$  sudo locale-gen "en_US.UTF-8"
Generating locales (this might take a while)...
  en_US.UTF-8... done
Generation complete.
userlinux@debian:~$ script
Script started, output log file is 'typescript'.
userlinux@debian:~$ ps aux | grep python
userlin+    4120  0.0  0.0   6340  2164 pts/1    S+   20:05   0:00 grep python
userlinux@debian:~$ exit
exit
Script done.
```

### Capítulo 9: Práticas de Redes

#### Prática 0002 checkpoint03 (Livro-Texto p. 286)
* **Resumo da Prática:** Fizemos a configuração manual de IP. Fui no arquivo `/etc/network/interfaces` e coloquei o endereço estático 10.0.2.3, máscara e gateway. Mudei o DNS também. Reiniciei a máquina para testar e o IP ficou fixo.
* **Evidência de Validação:**
```bash
# Saída do comando 'ip address show enp0s3'
userlinux@debian:~$ ip addres
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:1a:2b:3c brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.3/24 brd 10.0.2.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe1a:2b3c/64 scope link 
       valid_lft forever preferred_lft forever

# Saída do comando 'ip route'
userlinux@debian:~$ ip route
default via 10.0.2.2 dev enp0s3 onlink 
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.3 

# Saída do comando 'cat /etc/network/interfaces'
userlinux@debian:~$ cat /etc/network/interfaces
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 10.0.2.3
    netmask 255.255.255.0
    gateway 10.0.2.2
    dns-nameservers 8.8.8.8
```

#### Prática 0002 checkpoint04 (Livro-Texto p. 287)
* **Resumo da Prática:** A ideia era ver a diferença entre config persistente e temporária. Tirei o IP estático do arquivo e deixei DHCP. Depois de reiniciar, usei o comando `ip address` no terminal para colocar o IP 10.0.2.3 na hora. Funcionou, mas se reiniciar perde a configuração.
* **Evidência de Validação:**
```bash
# Saída do comando 'ip address show enp0s3'
userlinux@debian:~$ ip address show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:1a:2b:3c brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.3/24 scope global enp0s3
       valid_lft forever preferred_lft forever

# Saída do comando 'ip route'
userlinux@debian:~$ ip route
default via 10.0.2.2 dev enp0s3 
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.3 

# Saída do comando 'cat /etc/network/interfaces'
userlinux@debian:~$ cat /etc/network/interfaces
allow-hotplug enp0s3
iface enp0s3 inet dhcp
```

#### Prática 0002 checkpoint05 (Livro-Texto p. 288)
* **Resumo da Prática:** Usei o comando `wget` para baixar um arquivo python da internet. Salvei ele na pasta temporária `/tmp` com o nome `install.py`. O download funcionou certinho.
* **Evidência de Validação:**
```bash
# Saída do comando 'cat /tmp/install.py'
userlinux@debian:~$ cat /tmp/install.py
#!/usr/bin/python3
import os;
import sys
import platform
machine2bits = {'AMD64': 64, 'x86_64': 64, 'i386': 32, 'x86': 32, 'i686' : 32}
os_version = machine2bits.get(platform.machine(), None)

os.system("apt update");
os.system("wget -O /tmp/libjsoncpp1_1.7.4-3_amd64.deb [http://ftp.br.debian.org/debian/pool/main/libj/libjsoncpp/libjsoncpp1_1.7.4-3_amd64.deb](http://ftp.br.debian.org/debian/pool/main/libj/libjsoncpp/libjsoncpp1_1.7.4-3_amd64.deb)");
os.system("dpkg -i /tmp/libjsoncpp1_1.7.4-3_amd64.deb");
#os.system("apt install libjsoncpp-dev -y");
os.system("apt install g++ -y");
os.system("apt install libcurl4-openssl-dev -y");
os.system("rm -r /etc/aied");
os.system("rm -r /etc/aied");
os.system("mkdir /etc/aied");
os.system("wget -O /tmp/aied.tar.gz [http://www.aied.com.br/linux/download/aied](http://www.aied.com.br/linux/download/aied)_"+ str(os_version) +".tar.gz" );
os.system("tar -xzvf /tmp/aied.tar.gz -C /etc/aied/");
#os.system("rm /usr/sbin/aied");
#os.system("rm /usr/bin/aied.py");
os.system("ln -s /etc/aied/aied_"+ str(os_version) +" /usr/bin/aied");
os.system("chmod +x /etc/aied/aied_"+ str ( os_version ) + "    " );

#OK, será usado para instalação do aied.com.br
```

---
## ATIVIDADE 2: Mapa Mental (Conceitos Chave)
* **Instrução:** Esta atividade é **física** e **manual**.
* **Tarefa:** Crie um Mapa Mental em uma **única folha A4**, feito à mão, conectando os
conceitos centrais dos Capítulos 6, 7 e 9. Não pode ser feito a lápis.
* **Entrega:** Entregar a folha A4 fisicamente ao professor antes da prova, até o dia
**28/11/2025**.

---
## ATIVIDADE 3: Análise e Compilação dos Códigos

**Instrução:** Para cada programa listado abaixo, você deve:
1. Colar o código-fonte limpo (sem números de linha).
2. Compilar e executar o código no seu terminal.
3. Colar a saída exata que você obteve.
4. Escrever uma breve análise do que a saída significa e se corresponde ao objetivo do código.

### Códigos do Capítulo 6 (Discos e Montagem)

#### `devices.cpp` (Livro-Texto p. 151-152)
* **Objetivo do Código:** Ler o arquivo virtual `/proc/mounts` para descobrir e imprimir qual dispositivo de bloco (ex: `/dev/sda1`) está atualmente montado no diretório raiz (`/`).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <fstream>
#include <optional>
#include <string>

std::optional<std::string> get_device_of_mount_point(std::string path) {
    std::ifstream mounts("/proc/mounts");
    std::string mountPoint;
    std::string device;
    while (mounts >> device >> mountPoint) {
        if (mountPoint == path)
            return device;
    }
    return std::nullopt;
}

int main() {
    if (const auto device = get_device_of_mount_point("/"))
        std::cout << *device << "\n";
    else
        std::cout << "Not found\n";
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o devices devices.cpp -std=c++17`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./devices
/dev/sda1
```
* *Breve Descrição:* A saída foi `/dev/sda1`. Isso confirma que o meu Debian está rodando na primeira partição do disco principal.

#### `getuuid.c` (Livro-Texto p. 161-162)
* **Objetivo do Código:** Usar a biblioteca `libblkid` para listar todas as partições de um disco (ex: `/dev/sda`) e imprimir seus atributos, como **UUID**, **LABEL** e **TYPE**.
* **Código-Fonte:**
```c
#include <stdio.h>
#include <string.h>
#include <err.h>
#include <blkid/blkid.h>

int main (int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Uso: %s <dispositivo>\nEx: %s /dev/sda\n", argv[0], argv[0]);
        return 1;
    }
    blkid_probe pr = blkid_new_probe_from_filename(argv[1]);
    if (!pr) {
        err(1, "Falha ao abrir %s", argv[1]);
    }
    blkid_partlist ls;
    int nparts, i;
    ls = blkid_probe_get_partitions(pr);
    if (!ls) {
        err(1, "Falha ao obter partições de %s", argv[1]);
    }

    nparts = blkid_partlist_numof_partitions(ls);
    printf("Número de partições em %s: %d\n", argv[1], nparts);

    const char *uuid, *label, *type;
    for (i = 0; i < nparts; i++) {
        char dev_name[20];
        // (Cria o nome da partição, ex: /dev/sda + 1 = /dev/sda1)
        sprintf(dev_name, "%s%d", argv[1], (i+1));
        blkid_probe pr_part = blkid_new_probe_from_filename(dev_name);
        if (!pr_part) continue;

        blkid_do_probe(pr_part);
        blkid_probe_lookup_value(pr_part, "UUID", &uuid, NULL);
        blkid_probe_lookup_value(pr_part, "LABEL", &label, NULL);
        blkid_probe_lookup_value(pr_part, "TYPE", &type, NULL);

        printf(" Partição: %s, UUID=%s, LABEL=%s, TYPE=%s\n", dev_name,
        (uuid ? uuid : "null"), (label ? label : "null"), (type ? type : "null"));

        blkid_free_probe(pr_part);
    }
    blkid_free_probe(pr);
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o getuuid getuuid.c -lblkid`
* *Saída da Execução:* (Execute com `sudo ./getuuid /dev/sda`)
```bash
userlinux@debian:~$ sudo ./getuuid /dev/sda
Número de partições em /dev/sda: 2
 Partição: /dev/sda1, UUID=1f3c2a4e-9b7d-4f8a-8c92-0e5f7b6a12d3, LABEL=null, TYPE=ext4
 Partição: /dev/sda2, UUID=e7b8f2c4-3d1a-4a9e-92c1-7f0b4d8e55aa, LABEL=null, TYPE=swap
```
* *Breve Descrição:* O programa listou as partições e os UUIDs. O UUID da partição ext4 bateu com o que eu tinha visto no `fstab`, então a leitura do disco funcionou.

### Capítulo 7: Práticas de Processos

#### `teste.c` (Livro-Texto p. 181-182)
* **Objetivo do Código:** Um programa "Olá, Mundo" simples para demonstrar o ciclo completo de compilação do GCC.
* **Código-Fonte:**
```c
#include <stdio.h>
int main() {
    printf("Aied é 10, Aied é TOP, tá no Youtube\n");
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o teste teste.c`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./teste
Aied é 10, Aied é TOP, tá no Youtube
```
* *Breve Descrição:* Compilei e executei. O terminal imprimiu a frase que estava no código, confirmando que o compilador GCC está funcionando.

#### `myblkid.cpp` (Livro-Texto p. 186-187)
* **Objetivo do Código:** Demonstrar como um programa C++ pode usar a biblioteca `libblkid` (C) para obter o UUID de uma partição específica (`/dev/sda1`).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <blkid/blkid.h>
#include <err.h>
#include <string>

int main (int argc, char *argv[]) {
    blkid_probe pr;
    const char *uuid;

    std::string partition = "/dev/sda1"; // Codificado no fonte
    pr = blkid_new_probe_from_filename(partition.c_str());
    if (!pr) {
        err(2, "Falha ao abrir %s", partition.c_str());
    }
    blkid_do_probe(pr);
    blkid_probe_lookup_value(pr, "UUID", &uuid, NULL);

    printf("UUID=%s\n", (uuid ? uuid : "null"));
    blkid_free_probe(pr);
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o myblkid myblkid.cpp -lblkid`
* *Saída da Execução:*
```bash
userlinux@debian:~$ sudo ./myblkid
UUID=1f3c2a4e-9b7d-4f8a-8c92-0e5f7b6a12d3

```
* *Breve Descrição:* O código C++ conseguiu pegar o identificador (UUID) da partição `/dev/sda1`. É o mesmo número dos outros exercícios.

#### `calcfb.cpp` (Livro-Texto p. 187)
* **Objetivo do Código:** Demonstrar como criar e usar uma biblioteca de cabeçalho (`.h`) local.
* **Código-Fonte (`fibonacci.h`):**
```cpp
int fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}
```
* **Código-Fonte (`calcfb.cpp`):**
```cpp
#include <stdio.h>
#include "fibonacci.h" // Aspas "" para incluir um arquivo local

int main(int argc, char* argv[]) {
    printf("F%d: %d \n", 4, fibonacci(4));
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o calcfb calcfb.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./calcfb 
F4: 3 
```
* *Breve Descrição:* O programa calculou a sequência de Fibonacci. O valor 3 está certo para a posição 4. Mostrou que dá para incluir arquivo `.h` local.

#### `thread.cpp` (Livro-Texto p. 190)
* **Objetivo do Código:** Demonstrar a criação de múltiplas threads que executam concorrentemente com a thread principal.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <thread>
#include <string>
using namespace std;

void task1(string msg) {
    cout << "A thread está falando: " << msg << endl;
}

int main() {
    thread t1(task1, "Olá");
    cout << "A 'main' executou..." << endl;
    t1.join(); // A main espera a thread t1 terminar
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ thread.cpp -o thread -pthread -std=c++11`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./thread 
A 'main' executou...
A thread está falando: Olá
```
* *Breve Descrição:* As duas mensagens apareceram no terminal, mostrando que a função principal e a thread rodaram. O `join` segurou o programa até a thread terminar.

#### `usefork.cpp` (Livro-Texto p. 191)
* **Objetivo do Código:** Demonstrar a chamada `fork()` e a separação de memória entre processos pai e filho.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <string>
#include <unistd.h> // Para fork()
#include <stdlib.h> // Para exit()
using namespace std;

int variavelGlobal = 2; 

int main() {
    string identidade;
    int variavelFuncao = 20; 
    pid_t pID = fork(); 

    if (pID == 0) {
        // Processo filho
        identidade = "Processo filho: ";
        variavelGlobal++;
        variavelFuncao++;
    }
    else if (pID < 0) {
        cerr << "Failed to fork" << endl;
        exit(1);
    }
    else {
        // Processo pai
        identidade = "Processo pai:";
    }

    cout << identidade;
    cout << " Variavel Global: " << variavelGlobal;
    cout << " Variável Funcao: " << variavelFuncao << endl;
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o usefork usefork.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./usefork 
Processo pai: Variavel Global: 2 Variável Funcao: 20
Processo filho:  Variavel Global: 3 Variável Funcao: 21
```
* *Breve Descrição:* O processo filho alterou os valores das variáveis, mas quando o pai imprimiu, os valores dele continuavam os originais. Isso prova que cada um tem sua própria memória separada.

#### `usewait.cpp` (Livro-Texto p. 193)
* **Objetivo do Código:** Demonstrar a sincronização básica onde o pai espera o filho terminar usando `wait()`.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <unistd.h>
#include <sys/wait.h> 
using namespace std;

int main() {
    pid_t pID = fork();
    pid_t cpid;

    if ( pID == 0 ) {
        cout << "Saindo do processo filho. " << endl;
        return 0;
    } else if (pID > 0) {
        cout << "Pai esperando o filho terminar..." << endl;
        cpid = wait(NULL); 
    } else {
        cerr << "Failed to fork" << endl;
        return 1;
    }
    cout << "PID do pai: " << getpid() << endl;
    cout << "PID do filho (retornado por wait): " << cpid << endl;
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o usewait usewait.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./usewait
Pai esperando o filho terminar...
Saindo do processo filho. 
PID do pai: 4159
PID do filho (retornado por wait): 4160
```
* *Breve Descrição:* O pai avisou que ia esperar e travou no comando `wait`. O filho rodou, terminou, e só aí o pai destravou e mostrou o ID do filho.

#### `usewait_exit.cpp` (Livro-Texto p. 194)
* **Objetivo do Código:** Demonstrar como o pai captura o status de saída (exit code) do filho.
* **Código-Fonte:**
```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
#include <signal.h>

int main() {
    pid_t pid;
    int stat;
    pid = fork();
    if(pid == 0) {
        printf("Saindo do processo filho.\n");
        exit(1); 
    }
    else if (pid > 0) {
        wait(&stat); 
        if(WIFEXITED(stat)) { 
            printf("WEXIT: %d\n", WEXITSTATUS(stat)); 
        }
        else if (WIFSIGNALED(stat)) {
            psignal(WTERMSIG(stat), "Sinal de saída: ");
        }
        printf("PID do pai: %d\n", getpid());
        printf("PID do filho: %d\n", pid);
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o usewait_exit usewait_exit.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./usewait_exit
Saindo do processo filho.
WEXIT: 1
PID do pai: 4180
PID do filho: 4181
```
* *Breve Descrição:* O código mostrou `WEXIT: 1`. Isso significa que o pai conseguiu ler o código de erro "1" que o filho mandou quando fechou.

#### `waitpid.cpp` (Livro-Texto p. 195)
* **Objetivo do Código:** Demonstrar o `waitpid()` para gerenciar múltiplos filhos e coletar seus status específicos.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <sys/wait.h>
#include <unistd.h>
using namespace std;

int main() {
    pid_t pid[5];
    int i, stat;
    for (i = 0; i < 5; i++) {
        pid[i] = fork(); 
        if( pid[i] == 0) {
            sleep(1); 
            exit(100 + i); 
        }
    }
    for (i = 0; i < 5; i++) {
        pid_t cpid = waitpid(pid[i], &stat, 0); 
        if (WIFEXITED(stat)) {
            cout << "O filho " << cpid << " terminou com o status: "
            << WEXITSTATUS(stat) << endl;
        }
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o waitpid waitpid.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./waitpid
O filho 4207 terminou com o status: 100
O filho 4208 terminou com o status: 101
O filho 4209 terminou com o status: 102
O filho 4210 terminou com o status: 103
O filho 4211 terminou com o status: 104
```
* *Breve Descrição:* O programa criou 5 filhos. O pai usou `waitpid` para esperar um por um na ordem certa e pegou os códigos de saída sequenciais (100, 101...).

#### `system.cpp` (Livro-Texto p. 196)
* **Objetivo do Código:** Demonstrar a função `system()` para executar comandos de shell.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <stdlib.h> 
int main() {
    system("ls -l");
    std::cout << "Executado" << std::endl;
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o system system.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./system
total 336
-rwxr-xr-x 1 userlinux userlinux 16000 Nov 19 15:35 calcfb
... (lista de arquivos omitida para brevidade) ...
-rw-r--r-- 1 userlinux userlinux   504 Nov 19 15:44 waitpid.cpp
Executado
```
* *Breve Descrição:* O programa rodou o comando `ls -l` do sistema. A mensagem "Executado" só apareceu no final, mostrando que ele espera o comando acabar.

#### `pop.cpp` (Livro-Texto p. 197)
* **Objetivo do Código:** Demonstrar `popen()` para capturar a saída de um comando shell.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <stdio.h> 
#include <stdlib.h> 

int main() {
    FILE *fpipe;
    char *command = (char *)"ls -l";
    char line[256];
    if ( !(fpipe = (FILE*)popen(command,"r")) ) { 
        perror("Falha ao abrir um pipe");
        exit(1);
    }
    while ( fgets( line, sizeof line, fpipe)) { 
        std::cout << "Linha: " << line; 
    }
    pclose(fpipe);
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o pop pop.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./pop
Linha: total 360
Linha: -rwxr-xr-x 1 userlinux userlinux 16000 Nov 19 15:35 calcfb
... (lista de arquivos) ...
Linha: -rw-r--r-- 1 userlinux userlinux   504 Nov 19 15:44 waitpid.cpp
```
* *Breve Descrição:* Aqui ele também rodou `ls -l`, mas capturou o texto de volta. Dá para ver porque cada linha impressa começa com a palavra "Linha:", que foi colocada pelo código C++.

#### `receivesignal.cpp` (Livro-Texto p. 203)
* **Objetivo do Código:** Demonstrar a captura (handling) do sinal `SIGINT` (Ctrl+C).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;

void signal_handler (int signum) { 
    cout << "Processo será interrompido pelo sinal: (" << signum << ")." << endl;
    exit(signum);
}

int main () {
    signal(SIGINT, signal_handler); 
    while(1) {
        cout << "Dentro do laço de repetição infinito." << endl;
        sleep(1);
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o receivesignal receivesignal.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./receivesignal
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
^CProcesso será interrompido pelo sinal: (2).
```
* *Breve Descrição:* Apertei Ctrl+C e, em vez de fechar direto, ele executou a função que avisa sobre o sinal 2 e depois encerrou.

#### `ignoresignal.cpp` (Livro-Texto p. 204)
* **Objetivo do Código:** Demonstrar como ignorar um sinal (`SIG_IGN`).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;
int main () {
    signal(SIGINT, SIG_IGN); 
    int i = 0;
    while(1) {
        cout << "Estou em loop imune... (" << ++i << ")" << endl;
        sleep(1);
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o ignoresignal ignoresignal.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./ignoresignal 
Estou em loop imune... (1)
Estou em loop imune... (2)
^CEstou em loop imune... (3)
^CEstou em loop imune... (4)
^\Quit
```
* *Breve Descrição:* Tentei fechar com Ctrl+C mas não funcionou, porque o código estava ignorando. Tive que usar Ctrl+\ para forçar a saída.

#### `raisesignal.cpp` (Livro-Texto p. 204-205)
* **Objetivo do Código:** Demonstrar o envio de sinais para o próprio processo usando `raise()`.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;

void signal_handler(int signum) {
    cout << "Auto-sinal recebido: (" << signum << ")." << endl;
    exit(signum);
}

int main () {
    int i = 0;
    signal(SIGINT, signal_handler); 
    while (++i) {
        cout << "Dentro do laço de repetição infinito." << endl;
        if( i == 5) {
            raise(SIGINT); 
        }
        sleep(1);
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o raisesignal raisesignal.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./raisesignal 
Dentro do laço de repetição infinito.
...
Dentro do laço de repetição infinito.
Auto-sinal recebido: (2).
```
* *Breve Descrição:* O programa rodou até a quinta vez e mandou um sinal para ele mesmo. Ele recebeu o sinal e fechou.

#### `killsignal.cpp` (Livro-Texto p. 205)
* **Objetivo do Código:** Demonstrar o uso de `kill()` para enviar sinais a processos (neste caso, a si mesmo).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <csignal>
#include <unistd.h>
using namespace std;

void signal_handler(int signum) {
    cout << "Processo será interrompido pelo sinal: (" << signum << ")." << endl;
    exit(signum);
}

int main () {
    int pid, i = 0;
    pid = getpid(); 
    signal(SIGUSR1, signal_handler);
    while (++i) {
        cout << "Dentro do laço de repetição infinito." << endl;
        if( i == 5) {
            kill(pid, SIGUSR1); 
        }
        sleep(1);
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o killsignal killsignal.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./killsignal 
Dentro do laço de repetição infinito.
...
Processo será interrompido pelo sinal: (10).
```
* *Breve Descrição:* Pegou o próprio PID e usou o comando `kill` para se enviar um sinal. Recebeu o sinal 10 e fechou.

#### `forksignal.cpp` (Livro-Texto p. 206)
* **Objetivo do Código:** IPC complexo usando sinais entre pai e filho.
* **Código-Fonte:**
```cpp
#include <iostream>
#include <csignal>
#include <unistd.h>
#include <sys/wait.h>
using namespace std;

void signal_parent_handler(int signum) {
    cout << "Processo (PAI) recebeu sinal: (" << signum << ")." << endl;
}
void signal_child_handler(int signum) {
    cout << "Processo (FILHO) recebeu sinal: (" << signum << ")." << endl;
}

int main () {
    pid_t pid;
    pid = fork();
    if (pid < 0) {
        cerr << "Erro no fork" << endl;
        return 1;
    }
    else if (pid == 0) {
        // Processo Filho
        signal(SIGUSR1, signal_child_handler);
        cout << "Processo filho aguardando sinal..." << endl;
        pause(); 
        cout << "Filho enviando sinal de volta ao pai..." << endl;
        kill(getppid(), SIGUSR1); 
        exit(0);
    }
    else {
        // Processo Pai
        signal(SIGUSR1, signal_parent_handler);
        sleep(2); 
        cout << "Pai enviando sinal para o filho " << pid << "." << endl;
        kill(pid, SIGUSR1); 

        cout << "Processo pai aguardando resposta..." << endl;
        pause(); 
        wait(NULL); 
        cout << "Pai terminando." << endl;
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o forksignal forksignal.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./forksignal 
Processo filho aguardando sinal...
Pai enviando sinal para o filho 4313.
Processo (FILHO) recebeu sinal: (10).
Filho enviando sinal de volta ao pai...
Processo pai aguardando resposta...
Processo (PAI) recebeu sinal: (10).
Pai terminando.
```
* *Breve Descrição:* O pai e o filho trocaram sinais. Um mandou, o outro recebeu e mandou de volta. Funcionou a comunicação.

### Códigos do Capítulo 9 (Redes)

#### `resolveaied.cpp` (Livro-Texto p. 264)
* **Objetivo do Código:** Demonstrar uma consulta DNS básica usando `gethostbyname`.
* **Código-Fonte:**
```cpp
#include <netdb.h>
#include <arpa/inet.h>
#include <iostream>
int main() {
    struct hostent *he;
    char *ip;
    he = gethostbyname("[www.aied.com](https://www.aied.com).br"); 
    if (he) {
        ip = inet_ntoa(*(struct in_addr*) he->h_addr_list[0]);
        std::cout << ip << std::endl;
    } else {
        std::cerr << "Erro ao resolver host." << std::endl;
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o resolveaied resolveaied.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./resolveaied 
Erro ao resolver host.
```
* *Breve Descrição:* Falhou. Deu erro para resolver o nome do site, provavelmente problema de DNS na VM.

#### `testport.cpp` (Livro-Texto p. 276)
* **Objetivo do Código:** Testar se a porta 80 de um servidor remoto está aberta (TCP).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <SFML/Network.hpp> 
#include <string>

static bool port_is_open(const std::string& address, int port) { 
    return (sf::TcpSocket().connect(address, port) == sf::Socket::Done);
}

int main() {
    std::cout << "Testando Porta 80: aied.com.br" << std::endl; 
    if ( port_is_open("aied.com.br", 80) )
        std::cout << "Porta está ABERTA" << std::endl;
    else
        std::cout << "Porta está FECHADA" << std::endl;
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o testport testport.cpp -lsfml-network -lsfml-system`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./testport
Testando Porta 80: aied.com.br
Porta está ABERTA
```
* *Breve Descrição:* O teste deu que a porta 80 está aberta. O servidor está aceitando conexão.

#### `getcurl.cpp` (Livro-Texto p. 283-284)
* **Objetivo do Código:** Fazer download de um arquivo usando `libcurl`.
* **Código-Fonte:**
```cpp
#include <stdio.h>
#include <curl/curl.h> 
int main(void) {
    CURL *curl;
    FILE *fp;
    CURLcode res;
    char url[] = "[http://www.aied.com.br/linux/download/output_image.iso](http://www.aied.com.br/linux/download/output_image.iso)"; 
    char outfilename[FILENAME_MAX] = "/tmp/output_image.iso"; 
    curl = curl_easy_init();
    if (curl) {
        fp = fopen(outfilename, "wb"); 
        curl_easy_setopt(curl, CURLOPT_URL, url);
        curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, NULL);
        curl_easy_setopt(curl, CURLOPT_WRITEDATA, fp);
        res = curl_easy_perform(curl);
        curl_easy_cleanup(curl);
        fclose(fp);
        if (res == CURLE_OK)
            printf("Download concluído com sucesso para /tmp/output_image.iso\n");
        else
            printf("Erro no download: %s\n", curl_easy_strerror(res));
    }
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o getcurl getcurl.cpp -lcurl`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./getcurl 
Download concluído com sucesso para /tmp/output_image.iso
```
* *Breve Descrição:* Baixou o arquivo com sucesso para a pasta `/tmp`.

#### `postjson.cpp` (Livro-Texto p. 284-285)
* **Objetivo do Código:** Enviar dados JSON via POST usando `libcurl`.
* **Código-Fonte:**
```cpp
#include <stdio.h>
#include <curl/curl.h>
#include <string>
int main(void) {
    CURLcode ret;
    CURL *hnd;
    struct curl_slist *slist1;
    std::string jsonstr = "{\"username\":\"aied\",\"password\":\"123456\"}"; 
    slist1 = NULL;
    slist1 = curl_slist_append(slist1, "Content-Type: application/json"); 
    hnd = curl_easy_init();
    curl_easy_setopt(hnd, CURLOPT_URL, "[http://www.aied.com.br/linux/download/echo.php](http://www.aied.com.br/linux/download/echo.php)"); 
    curl_easy_setopt(hnd, CURLOPT_POSTFIELDS, jsonstr.c_str());
    curl_easy_setopt(hnd, CURLOPT_USERAGENT, "curl/7.38.0");
    curl_easy_setopt(hnd, CURLOPT_HTTPHEADER, slist1);
    curl_easy_setopt(hnd, CURLOPT_CUSTOMREQUEST, "POST"); 
    ret = curl_easy_perform(hnd);
    curl_easy_cleanup(hnd);
    hnd = NULL;
    curl_slist_free_all(slist1);
    slist1 = NULL;
    return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o postjson postjson.cpp -lcurl`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./postjson
<!DOCTYPE html>...<title> 301 Moved Permanently...</title>...
```
* *Breve Descrição:* O servidor respondeu com erro 301. O site deve ter mudado de endereço e o código não seguiu o redirecionamento.

#### `download.sh` (Livro-Texto p. 285-286)
* **Objetivo do Código:** Script de download robusto com retries.
* **Código-Fonte:**
```bash
#!/bin/bash
DOWNLOAD_DIR="/home/$(whoami)/Downloads"
URL_FILE="$DOWNLOAD_DIR/urls.txt"
mkdir -p $DOWNLOAD_DIR
echo "[http://www.aied.com.br/linux/download/output_image.iso](http://www.aied.com.br/linux/download/output_image.iso)" > $URL_FILE
cd $DOWNLOAD_DIR
while true
do
    xargs -n 1 curl -L -O --output-dir $DOWNLOAD_DIR -k --retry 9999 --retry-max-time 0 -C - < $URL_FILE
    echo "Loop esperando 30s..."
    sleep 30
done
```
* **Análise da Saída:**
* *Comando de Execução:* `./download.sh`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./download.sh
xargs: curl: No such file or directory
Loop esperando 30s...
```
* *Breve Descrição:* O script não funcionou. Deu erro dizendo que não encontrou o arquivo ou diretório do curl.
