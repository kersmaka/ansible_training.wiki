https://www.redhat.com/sysadmin/build-VM-fast-ansible

Connect to ansible parent:

```
C:\Users\admin>ssh root@ansible_parent
```

Grab a list of current running vm's:

```
root@ansibleparent:~# virsh list --all

```
Spinning up a new VM:

```
ansible-playbook -K /home/mgearha1/ansible/kvmlab/kvm_provision.yaml  -e vm=f40-lab00
```

Location of playbook that provisions a VM using the "kvm_provision" role located in "/home/mgearha1/ansible/kvmlab/roles/"

```
/home/mgearha1/ansible/kvmlab/kvm_provision.yaml
```

_**Note:** Roles let you automatically load related vars, files, tasks, handlers, and other Ansible artifacts based on a known file structure. After you group your content into roles, you can easily reuse them and share them with other users._

Files used by in the kvm_provision role:

* defaults/main.yml
* tasks/main.yml
* templates/something.j2


**1. defaults/main.yml**

> defaults/main.yml: very low precedence values for variables provided by the role. A role’s own defaults will take priority over other role’s defaults, but any/all other variable sources will override this.
```
/home/mgearha1/ansible/kvmlab/roles/kvm_provision/defaults/main.yml
```
```
root@ansibleparent:/home/mgearha1/ansible/kvmlab/roles/kvm_provision/defaults# cat main.yml
---
#defaults file for kvm_provision
base_image_name: Fedora-Cloud-Base-Generic.x86_64-40-1.14.qcow2
base_image_url: https://download.fedoraproject.org/pub/fedora/linux/releases/40/Cloud/x86_64/images/{{ base_image_name }}
base_image_sha: ac58f3c35b73272d5986fa6d3bc44fd246b45df4c334e99a07b3bbd00684adee
libvirt_pool_dir: "/var/lib/libvirt/images"
vm_name: f40-dev
vm_vcpus: 2
vm_ram_mb: 2048
vm_net: default
vm_root_pass: test123
cleanup_tmp: no
ssh_key: /root/.ssh/id_rsa.pub
```

**2. tasks/main.yml**

> tasks/main.yml: a list of tasks that the role provides to the play for execution.

```
/home/mgearha1/ansible/kvmlab/roles/kvm_provision/tasks/main.yml
```
```
root@ansibleparent:/home/mgearha1/ansible/kvmlab/roles/kvm_provision# cat tasks/main.yml
---
# tasks file for kvm_provision
- name: Ensure requirements in place
  package:
    name:
      - guestfs-tools
      - python3-libvirt
    state: present
  become: yes

- name: Get VMs list
  community.libvirt.virt:
    command: list_vms
  register: existing_vms
  changed_when: no

- name: Create VM if not exists
  block:

  - name: Download base image
    get_url:
      url: "{{ base_image_url }}"
      dest: "/tmp/{{ base_image_name }}"
      checksum: "sha256:{{ base_image_sha }}"

  - name: Copy base image to libvirt directory
    copy:
      dest: "{{ libvirt_pool_dir }}/{{ vm_name }}.qcow2"
      src: "/tmp/{{ base_image_name }}"
      force: no
      remote_src: yes
      mode: 0660
    register: copy_results

  - name: Configure the image
    command: virt-customize -a {{ libvirt_pool_dir }}/{{ vm_name }}.qcow2 \
          --hostname {{ vm_name }} \
          --root-password password:{{ vm_root_pass }} \
          --ssh-inject 'root:file:{{ ssh_key }}' \
    when: copy_results is changed

  - name: Define vm
    community.libvirt.virt:
      command: define
      xml: "{{ lookup('template', 'vm-template.xml.j2') }}"
    when: "vm_name not in existing_vms.list_vms"

  - name: Ensure VM is started
    community.libvirt.virt:
      name: "{{ vm_name }}"
      state: running
    register: vm_start_results
    until: "vm_start_results is success"
    retries: 15
    delay: 2

  - name: Ensure temporary file is deleted
    file:
      path: "/tmp/{{ base_image_name }}"
      state: absent
    when: cleanup_tmp | bool
```


**3. templates/something.j2**

> templates/something.j2: templates to use in the role or child roles.

```
/home/mgearha1/ansible/kvmlab/roles/kvm_provision/templates/vm-template.xml.j2
```
```
root@ansibleparent:/home/mgearha1/ansible/kvmlab/roles/kvm_provision# cat templates/vm-template.xml.j2
<domain type='kvm'>
  <name>{{ vm_name }}</name>
  <memory unit='MiB'>{{ vm_ram_mb }}</memory>
  <vcpu placement='static'>{{ vm_vcpus }}</vcpu>
  <os>
    <type arch='x86_64' machine='pc-q35-5.2'>hvm</type>
    <boot dev='hd'/>
  </os>
  <cpu mode='host-model' check='none'/>
  <devices>
    <emulator>/usr/bin/qemu-system-x86_64</emulator>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='{{ libvirt_pool_dir }}/{{ vm_name }}.qcow2'/>
      <target dev='vda' bus='virtio'/>
      <address type='pci' domain='0x0000' bus='0x05' slot='0x00' function='0x0'/>
    </disk>
    <interface type='network'>
      <source network='{{ vm_net }}'/>
      <model type='virtio'/>
      <address type='pci' domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
    </interface>
    <channel type='unix'>
      <target type='virtio' name='org.qemu.guest_agent.0'/>
      <address type='virtio-serial' controller='0' bus='0' port='1'/>
    </channel>
    <channel type='spicevmc'>
      <target type='virtio' name='com.redhat.spice.0'/>
      <address type='virtio-serial' controller='0' bus='0' port='2'/>
    </channel>
    <input type='tablet' bus='usb'>
      <address type='usb' bus='0' port='1'/>
    </input>
    <input type='mouse' bus='ps2'/>
    <input type='keyboard' bus='ps2'/>
    <graphics type='spice' autoport='yes'>
      <listen type='address'/>
      <image compression='off'/>
    </graphics>
    <video>
      <model type='qxl' ram='65536' vram='65536' vgamem='16384' heads='1' primary='yes'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x0'/>
    </video>
    <memballoon model='virtio'>
      <address type='pci' domain='0x0000' bus='0x06' slot='0x00' function='0x0'/>
    </memballoon>
    <rng model='virtio'>
      <backend model='random'>/dev/urandom</backend>
      <address type='pci' domain='0x0000' bus='0x07' slot='0x00' function='0x0'/>
    </rng>
  </devices>
</domain>
```
