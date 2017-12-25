# Vagrants - керування віртуальними машинами
- https://www.vagrantup.com/docs/

### Intro
Vagrant - тулза для зручено керування віртуальними машинами.
Оптимальним є викоратання віртуальних машин провайдера VirtualBox (хоча можна й розвести холівар на тему "який провайдер віртуалізації самий трушний").

По суті, Vagrant складається з утиліти командної стрічки, та файлу конфігурації Vagrantfile.

Vagrantfile - це однойменний файл, що містить інструкції щодо віртуальних машин - їхню кількість, ІР, хостнейми, та інше.

`vagrant` - це утиліта для керування машинами.


### Встановлення

`dnf install vagrant`

`dnf install virtualbox` ([here](https://www.if-not-true-then-false.com/2010/install-virtualbox-with-yum-on-fedora-centos-red-hat-rhel/))

### Використання

Створити Vagrantfile (або стягнути вже [існуючий](https://github.com/dnullsecops/vagrants))

Запустити віртуалки:

`vagrant up --provider virtualbox`

Створити [snapshot](https://www.vagrantup.com/docs/cli/snapshot.html)

`vagrant snapshot save clean`

Розгорнути snapshot:

`vagrant snapshot restore clean`