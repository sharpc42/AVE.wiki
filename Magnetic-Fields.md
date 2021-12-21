Let's show off magnetic fields in Athena++ using the AVE.

Run the AVE with `./ave.py` and do both simulation and visualization. This will go faster than with the "jet" problem!

When prompted, enter "rotor" for the magnetohydrodynamic rotor problem. 

After the warning, choose density, and for minimum put "0" and for maximum put "10." These correspond to some code units where the maximum is normalized to 10 in the author's design, perhaps arbitrarily -- although this distinguishes with using "0" for max in the AVE because there's no way to program for that ahead of time. If you didn't know 10 was the max here, you could have just put 0 for max, and the AVE would have figured it out.

Athena will newly configure mainly because it is a new problem, but also because it is smart enough to detect magnetic fields; notice that unlike with the "jet" problem you didn't have to be asked. Unfortunately "false negatives" are still possible, which is why for regular hydrodynamic problems you may still be prompted to be sure.

Once the simulation is finished running, the animation that automatically opens for you will show a blob of density being torqued around and twisted into a rotor-like shape. Why is this happening? 

If you look in the parameter input file in the Athena `bin` folder, the file `athinput.rotor`, you'll see that there is a magnetic field strength `bx0` listed as a parameter under the block `<problem>`, along with essentially a rotational velocity `v0` for the region within radius `r0`. In this scenario's problem file, Athena is being told to fill the space with a uniform magnetic field (hard-coded in the x-direction or at angle 0) with the strength in code units defined by that strength parameter `bx0`**. The center region within radius `r0` is set spinning according to the speed `v0` amid this magnetic field. The dynamics that unfold are determined step-by-time-step by Athena integrating its underlying fluid mechanics equations, discretized to the finite, non-infinitesimal elements of a computer simulation.

** To be clear this is a naming choice; changing it to `by0` won't change the direction ;)

These are the kind of things that can be done with a problem file if you know C++ and want to take a crack at your own scenario. (The dream is to have a Python parser to simplify this process soon enough.) Regardless, this gets at a key use-case of AVE's design. Without touching any programming, any C++ or Python code, you can meaningfully change the exact scenario that unfolds just by changing these parameters.

Try it! Mess around with strength and speed values for the rotor problem, as well as some of the other `<problem>` block values, and re-run the AVE for each new test. This time, you shouldn't have to tell it about the problem or wait for a configuration; it sees and can read the parameter input file now in the `bin` folder, and Athena++ was already configured for rotor with magnetic fields from last time. This shows how you can quickly iterate with the AVE for the same problem.