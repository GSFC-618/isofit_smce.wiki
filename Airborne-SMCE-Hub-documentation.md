**To begin using the Airborne SMCE ISOFIT Hub instance, you first need to login to the hub environment with you username, password and MFA.  The Hub URL is:** https://hub.airborne.smce.nasa.gov/

![Screenshot 2025-05-15 at 10 14 03 AM](https://github.com/user-attachments/assets/1f2998cf-04ac-4f6a-9728-b753c3b11146)

Click the "Start My Server" button and select **ISOFIT Server**

![Screenshot 2025-05-15 at 10 15 18 AM](https://github.com/user-attachments/assets/3b53671d-5cb0-4000-b6e2-1dad72863658)

<br>

This will launch the ISOFIT instance in the Hub environment

![Screenshot 2025-05-15 at 10 16 26 AM](https://github.com/user-attachments/assets/98864ebb-1d9e-4718-9f98-835bbf7f3111)

Note: The environment make take a few minutes to fully load.

<br>

Once loaded you will see the main Launcher, which will look something like this:

![Screenshot 2025-05-15 at 10 29 34 AM](https://github.com/user-attachments/assets/4ed198e9-f4d5-4b10-b782-6b499636c117)

<br>

If this is your first time logging into the ISOFIT instance, you will need to first setup the ISOFIT inputs. You can do this by running the provided helper script ```dl_isofit_data.sh``` located in ```/opt/scripts```

Open a terminal in the launcher and type:
```bash /opt/scripts/dl_isofit_data.sh```

This will download the ISOFIT input datasets and examples:

![Screenshot 2025-05-15 at 10 32 34 AM](https://github.com/user-attachments/assets/392f3d93-a173-4f18-bd5b-61eb945f957f)

Once finished, you should see the following:

![Screenshot 2025-05-15 at 10 36 55 AM](https://github.com/user-attachments/assets/fa676fc2-8cee-46bf-b47f-e8bb3bfb643a)

First run:
```eval "$(mamba shell hook --shell bash)"```

Then run:
```mamba activate isofit```

<br>

At this point you can run an example provided with ISOFIT. For example, at the terminal command line you can run:

```
bash isofit_data/examples/20151026_SantaMonica/run.sh
```

within your $HOME directory

