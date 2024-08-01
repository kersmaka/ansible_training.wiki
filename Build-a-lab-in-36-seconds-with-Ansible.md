https://www.redhat.com/sysadmin/build-VM-fast-ansible

Connect to ansible parent:

```
C:\Users\admin>ssh root@ansible_parent
```

Grab a list of current running vm's:

```
root@ansibleparent:~# virsh list --all
```

Location of playbook that provisions a VM using the "kvm_provision" role located in "/home/mgearha1/ansible/kvmlab/roles/"

```
/home/mgearha1/ansible/kvmlab/kvm_provision.yaml
```

_**Note:** Roles let you automatically load related vars, files, tasks, handlers, and other Ansible artifacts based on a known file structure. After you group your content into roles, you can easily reuse them and share them with other users._

Files used by in the kvm_provision role:

- defaults/main.yml
- tasks/main.yml
- templates/vm-template.xml.j2

> **defaults/main.yml:** very low precedence values for variables provided by the role. A role’s own defaults will take priority over other role’s defaults, but any/all other variable sources will override this.

```
/home/mgearha1/ansible/kvmlab/roles/kvm_provision/defaults/main.yml
```
**Example:**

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