# WHAT IS LNG-CV

lng-cv may stand for _"language converter"_, _"linguistic converter"_, _"lenguaje convertido"_, and the like.

lng-cv constitutes a set of linguistic tools which allow **(a)** displaying pronunciation of a phrase and **(b)** converting between different (e.g., regional) norms of orthography when a word or some piece of text is provided as an argument directly from the command line.

Multiple modern and ancient languages are (projected to be) supported.

# SUPPORTED LANGUAGES

**1. English:** orthography

**2. Latin:** pronunciation & orthography

**3. Quechua:** orthography

**4. Tikuna:** pronunciation & orthography

Support for more languages (including **Polish**, **Spanish**) is under active development.

# INSTALLATION

**1a.** Download the binary "lng-cv" for Linux x86_64.

**1b.** Alternatively, lng-cv can be compiled from sources by Free Pascal:

fpc -Mdelphiunicode ./lng-cv.pas

**2a.** If access is denied, make the file executable:

sudo chmod +x ./lng-cv

**3a.** Install lng-cv via copying the binary to /usr/bin/

sudo cp lng-cv /usr/bin/

**3b.** On Fedora Silverblue / Kinoite:

sudo cp lng-cv /var/usrlocal/bin/

# USAGE

![help](https://i.postimg.cc/mZXngT3L/help.png)

# EXAMPLES

![usage-lat](https://i.postimg.cc/PJpQxnhJ/usage-lat.png)

![usage-tca](https://i.postimg.cc/9fyMcxv2/usage-tca.png)