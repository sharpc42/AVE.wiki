Okay, so you've downloaded the AVE and want just a nice, clean demonstration. This tutorial aims to give you just that.

Make sure you're in the AVE home directory, where the Athena++ installation should also be located. (The AVE currently needs it to be there.) If you installed using the `setup.sh` file, then everything should be good.

In your terminal, type in `./ave.py` to run the AVE. (If you did *not* run the setup file, then you may need to type `chmod +x ave.py` first to enable running it from the command line.) This launches the software.

It'll prompt you to choose to run a simulation, render a visualization, or both. For many cases, such as when you first start with a scenario of interest, option 3 makes sense since it will show you the results immediately after finishing the simulation. Let's choose that.

The idea of AVE is to manipulate your own parameter input file and move it to the Athena++ `bin` folder. Because we didn't move any parameter input files, the AVE will need to try to find it directly from your input *assuming* that it has the same name as the problem file ID it corresponds to; keep this in mind if you make your own scenario.

Go ahead and type in "jet" when prompted for a problem file ID, and press enter. 

A disclaimer about how the AVE handles this shows, then you'll be prompted for magnetic fields. Enter in "n" for no.

You'll be asked which physical variable you want to render. Enter "1" for density, as this most represents what you would "see" out in space.

The AVE needs to know the range of quantities to render via a spectrum of color. (No flexibility in changing color options for now.) Enter "0" for minimum density, because the least that could be there is zero. 

Now, *also* enter "0" for maximum density. This is an AVE cheat to render to the maximum quantity in the output data: useful if you don't necessarily know what to expect ahead of time. (However, if you did know, you'd need to put in a number translated to code units; see documentation.)

Athena++ will start to configure ahead of the simulation according to what the AVE generated from your inputs and/or detecting the problem ID from your parameter input file. This is only done if needed; the AVE will check to see if Athena++ happens to already be configured from a past run to save time. Since this a first run, no such prior config exists, so we'll have to sit through the process.

You may be asked to override previous output files; this may still show even if there are none. There's no harm done, so enter "y" for yes.

You'll be prompted to press any key to start the simulation. Do so. 

How long to wait will depend on the simulation. On my computer, the "jet" problem takes a bit over two minutes to finish. This can be shortened by shortening the simulation itself: by going into the parameter input file `athinput.jet` in the Athena++ installation's `bin` folder and adjusting the value for the parameter `tlim` under the block `time`.

You'll see in the `output` folder an output data file for each time step the simulation ran. These are *not* the bits of time that showed up while Athena++ was running. (Those were the computational time steps used to progress and increment the discretized fluid mechanics equations. Their size is determined by the simulated physics to enforce numerical stability.) Rather, in the parameter input file, you can find the `dt` value under the block `output2`. These are in time code units; see documentation. Athena++ outputs one data file at this interval in code time.

Now the visualization and rendering begins automatically. In addition to a `.csv` table file per output data file (one per time step) for your own personal use, the AVE renders images then strings them together like a flipbook to create an animation; after all, the business is to track dynamics and you can't see that as well with static pictures. Once everything is done,  the AVE will try to automatically open the animation for your viewing pleasure; it's otherwise located as `render.mp4` in your output folder.

That's it! A lot of exposition but it's a pretty simple and intuitive process after one or two tries. Just follow the prompts.