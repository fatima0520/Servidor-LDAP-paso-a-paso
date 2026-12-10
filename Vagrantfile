Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.fati.test"
    dns.vm.network "private_network", ip: "192.168.57.5"
    dns.vm.provision "shell", inline: "echo 'provisión dns pendiente'"
  end

  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.fati.test"
    negocio.vm.network "private_network", ip: "192.168.57.7"
    negocio.vm.provision "shell", inline: "echo 'provisión negocio pendiente'"
  end

  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap.fati.test"
    ldap.vm.network "private_network", ip: "192.168.57.8"
    ldap.vm.provision "shell", inline: "echo 'provisión ldap pendiente'"
  end
end