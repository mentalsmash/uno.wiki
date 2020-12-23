
Use the checklists in this page to help you in the process of setting up, and
deploying your own *UVN*.

- [UVN Configuration](#uvn-configuration)
- [Cell Configuration](#cell-configuration)
- [Particle Configuration](#particle-configuration)

## UVN Configuration

| Task | Outcome | Example Outcome |
|------|---------|---------|
|[Register a DNS domain name for your organization](#register-a-dns-domain-name-for-your-organization)| A valid DNS domain name under your control| `example.org` |
|[Allocate a subdomain for your UVN](#allocate-a-subdomain-for-your-uvn)| A subdomain of your organization is dedicated exclusively to UVN addresses| `uvn.example.org` |
|[Create a new YAML configuration for your UVN](#create-a-new-yaml-configuration-for-your-uvn)|A YAML file contaning your *UVN*'s configuration that can be passed to `uvn create`| `uvn.example.org.yml`|

### Register a DNS domain name for your organization

- It is much easier to set up domain names for all the nodes in your *UVN*
if you have access to your own domain name.
- Any domain registrar will do, as long as they allow you to create unlimited
subdomains (i.e. they allow you to transfer the domain to your own DNS
servers, or they provide you with an interface to manage arbitrary DNS
entries for your domain).
- Example registrars:
  - [Godaddy](https://www.godaddy.com)
  - [Google Domains](https://domains.google/)

### Allocate a subdomain for your UVN

- The subdomain will be used by **uno** as a unique identifier for the *UVN*.
- The subdomain will also be used by *cell agents* as the address to reach the
  *root agent*.
- The subdomain should be fully delegated to the DNS servers in the *UVN*
  (i.e. you shouldn't have any children of this domain served by your
   organization's DNS servers).
- *Agents* in the *UVN* will automatically define subdomains and addresses to
  identify all the dynamic endpoints they create.

### Create a new YAML configuration for your UVN

- Take advantage of **uno**'s support for YAML input whenever you can.
  - YAML files are far easier to read than scripts (and a lot less error prone).
  - They can can be versioned controlled, and passed directly to `uvn` commands.
- For example, You can create a new *UVN* by passing a YAML file to `uvn create -f <file>`.
- The file specifies global parameters for the *UVN*, but it can also include
  configurations for *cells*, *particles*, and *nameserver* entries.
- The file allows the whole *UVN* to be configured by a single call to `uvn create`,
  instead of requiring multiple calls to `uvn attach`, and `uvn ns`.
- E.g.:

```yaml
# Configure the UVN's global parameters
config:
    address: uvn.example.org
    admin: john@example.org
    admin_name: John Doe

# Attach some cells
cells:
  - name: jane-home
    admin_name: Jane Doe
    admin: jane@example.org
    location: Jane's House, Somewhere, Earth
    address: jane.example.org
  - name: john-home
    admin_name: John Doe
    admin: john@example.org
    location: John's House, Somewhere Else, Earth
    address: john.example.org
  - name: jj-lair
    admin_name: John Jr. Doe
    admin: jj@example.org
    location: Jane's Guest House, Somewhere Nearby, Earth
    address: jj.example.org

# Register some particles for mobile devices
particles:
  - name: jane-phone
    contact: jane@example.org
  - name: john-phone
    contact: john@example.org
  - name: jj-phone
    contact: jj@example.org
  - name: jj-tablet
    contact: jj@example.org

# Define some nameserver entries for useful known hosts
nameserver:
  jane-home:
    - hostname: gw.jane
      address: 192.168.1.1
  john-home:
    - hostname: gw.john
      address: 192.168.2.1
    - hostname: nas
      address: 192.168.2.2
  jj-lair:
    - hostname: gw.jj
      address: 192.168.3.1
    - hostname: workstation
      address: 192.168.3.10
      # Add "windows" tag so host won't be tested with ping
      tag: ["windows"]
    - hostname: server
      address: 192.168.3.15
```

### Point registry address to registry node.

## Cell Configuration

## Particle Configuration

