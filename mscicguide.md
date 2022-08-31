# MSCIC Guide

The Glicksberg and Nadkarni labs share a Microsoft Azure VM. Follow the steps below to request access to the data. You should receive a username shortly.

## Data Access

### Data Use Agreement (DUA)

* [ ] Complete the [MSCIC DUA](https://drive.google.com/file/d/1cya70feSzsO8GO3TYPRJB8cqww352gMi/view) (also located in `/forms-and-docs/DUA_MSCIC.pdf`)

### Submission

* [ ] Email the MSCIC DUA (above) to Dara Meyer (dara.meyer@mssm.edu) with Ben (ben.glicksberg@mssm.edu) CC'd.

* [ ] Complete the [MSCIC Onboarding Form](https://app.smartsheet.com/b/form/401a0e4404cc412fb7982c5f3022d9e0).

### Logging In

Logging into the VM requires an SSH client (for unix systems, you can just use the terminal). The IP address to your new VM is 10.102.16.5 To log into the VM you will use your username followed by ``@10.102.16.5 (ssh xxxxx@10.102.16.5)``.

Example of connection strings:

``ssh manbir.singh@mssm.edu@10.102.16.5``

``ssh manbir.singh@mountsinai.org@10.102.16.5``

``ssh manbir.singh@mtsinai.onmicrosoft.com@10.102.16.5``

``ssh singhm14@mtsinai.onmicrosoft.com@10.102.16.5``

Watch [this video](https://mtsinai-my.sharepoint.com/:v:/g/personal/manbir_singh_mssm_edu/EZKOvJoI5DFCj3xXqrAN4_gBwpAX_9BCcMXVG6uBri9DnA?e=9zQ8QY) for more detailed instructions on how to log in and use the VM.


### Best Practices

- Note that this VM is to be used **only** for COVID-related work, and not to be confused with the HPIMS VM.

-  There are pre-created folders for you in ``/datadrive`` in which we ask that you do all of your work in. There should be a folder with your name in it.

- Please do not store data in your home drive (ex: ``/home/manbir.singh``) rather store it in your assigned folder in the datadrive (ex: ``/datadrive/manbir_singh``).

- If you currently do not have a folder in your current ``/datadrive`` please feel free to create one or reach out to Manbir Singh (manbir.singh@mssm.edu) to create one.

- All users should have access to the data located in ``/sharepoint``.

- Delete unused files regularly. There is only 1TB of HDD Space.
