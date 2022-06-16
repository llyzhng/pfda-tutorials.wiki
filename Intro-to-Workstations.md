## Intro to Workstations 

[Workstations](https://precision.fda.gov/docs/workstations) are a class of interactive app on precisionFDA. This guide will focus on TTYD Workstations that provide an Ubuntu command-line terminal interface with sudo privileges and internet access. Importantly, to be able to use Workstations on precisionFDA, you need to request Workstation authorization by emailing precisionfda-support@dnanexus.com. 


### Running a Workstation

Once you have access to Workstations, you can run a Workstation by navigating to `My Home`, then select `Apps` from the side bar, and select the `Featured` section. The TTYD Workstation App is Named `pfda-ttyd`. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/ttyd-pfda-1.png]]

Next, selecting the `pfda-ttyd` App will take you to the page below where you can run the App by clicking `Run App`. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/ttyd-pfda-2-circle.jpg]]

Then, you can optionally name your workstation to easily find it in your Executions. The default is `pfda-ttyd` and here we are naming it `pfda-ttyd -- example`. Depending on your needs, you can select from various instance types from the drop-down menu by `Instance Type`. In this example, we are using `Baseline 4`. Finally to run the Workstation, hit `Run App`. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/ttyd-pfda-3.png]]


The following table lists the hardware configurations for the different instance types and was copied from https://precision.fda.gov/docs/creating_apps#dev-instance-types. 

| Instance type | # of CPU cores | Memory | Hard Disk Storage |
| :-----------: | :------------: | :----: | :---------------: |
| Baseline 2 | 2 | 4 GB | 32 GB |
| Baseline 4 | 4 |8 GB | 80 GB |
| Baseline 8 | 8 | 16 GB | 160 GB |
| Baseline 16 | 16 | 32 GB | 320 GB |
| Baseline 36 | 36 | 72 GB | 640 GB |
| |
| High Mem 2 | 2 | 16 GB | 32 GB |
| High Mem 4 | 4 | 32 GB | 80 GB |
| High Mem 8 | 8 | 64 GB | 160 GB |
| High Mem 16 | 16 | 128 GB | 320 GB |
| High Mem 32 | 32 | 256 GB | 640 GB |
| |
| High Disk 2 | 2 | 3.8 GB | 160 GB |
| High Disk 4 | 4 | 7.5 GB | 320 GB |
| High Disk 8 | 8 | 15 GB | 640 GB |
| High Disk 16 | 16 | 30 GB | 1280 GB |
| High Disk 36 | 36 | 60 GB | 2880 GB |
| |
| GPU 8 | 8 | 60 GB | 160 GB |


It may take a few minutes for your Workstation to start running. After the initial launch, you will be redirected to a page similar to below: 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/ttyd-pfda-4.png]]

The execution will start out in an idle state, then move to runnable, and finally running. Once it is running, you should see new buttons `Open Workstation` and `Sync Files`. Click `Open Workstation` to start using the Workstation. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/ttyd-pfda-5.png]]

The Workstation will open in a new tab, and you're ready to go! 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/ttyd-pfda-6.png]]