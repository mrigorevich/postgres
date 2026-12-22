# -*- mode: ruby -*-
# vi: set ft=ruby :

MACHINES = {
  :master => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "master",
        :net => [
          { :ip => "192.168.56.10", :adapter => 2, :virtualbox__intnet => "sqlnet" }
                ]
  },
  :slave => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "slave",
        :net => [
          { :ip => "192.168.56.20", :adapter => 2, :virtualbox__intnet => "sqlnet" }
                ]
  },
    :barman => {
        :box_name => "ubuntu/jammy64",
        :vm_name => "barman",
        :net => [
          { :ip => "192.168.56.30", :adapter => 2, :virtualbox__intnet => "sqlnet" }
                ]
  },

}
Vagrant.configure(2) do |config|
  config.vm.box_check_update = false
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
	  box.vm.box_architecture = "amd64" if boxconfig[:box_name] == "almalinux/9"
      box.vm.hostname = boxconfig[:vm_name]
      box.vm.synced_folder "./shared", "/home/vagrant/shared", # пробрасываем в ВМ каталог с хоста
          owner: "vagrant", 
          group: "vagrant"
	  box.vm.provider "virtualbox" do |v|
        v.memory = 1024
        v.cpus = 1
       end
      boxconfig[:net].each do |ipconf|
		box.vm.network("private_network", **ipconf)
      end
      if boxconfig.key?(:public)
        box.vm.network "public_network", boxconfig[:public]
      end
	  if boxconfig[:vm_name] == "barman"
		box.vm.provision "shell", inline: <<-SHELL
		mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
		apt-get update
		apt-get install -y barman-cli barman postgresql-client mc
		SHELL
	  else
	
		box.vm.provision "shell", inline: <<-SHELL
        mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
		apt-get update
		apt-get install -y postgresql postgresql-contrib barman-cli mc
      SHELL
	  end
	end
  end
end