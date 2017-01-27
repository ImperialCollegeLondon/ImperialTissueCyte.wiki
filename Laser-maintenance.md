# Maintaining laser

The nature of TissueCyte means the laser can spends large amounts of time turned on and emitting. Sometimes, a scan may be conducted over the course of several days or even left over the weekend. For this reason, keeping the laser well maintained can help a lot with ensuring that conditions are optimal for each scan and preventing situations where the laser may need to be replaced. 

## What to look out for

Below are some signs to look out for in the event the laser (Coherent Chameleon Ultra II) may be nearing the end of its lifetime.
* Low laser power and/or associated error warnings.
 * Sometimes laser won't warn of low laser power, but comparing the tuning curve of the laser with that of your laser unit may indicate that the laser power for your wavelengths is substantially lower than it out to be. This is something to look out for as you'll notice images from TissueCyte become darker.
* Issues mode locking and/or associated error warnings.
 * The Chameleon Ultra II unit may start to struggle mode locking when attempting to generate a specific laser wavelength. Sometimes the laser will flag with an error. You can attempt to run the _Initialise_ function to correct this. In other cases, the laser won't flag with an error but will be stuck on an endless loop trying to mode lock. This loop may also sporadically occur during imaging, in which case the laser stops emitting so tiles can start appearing blank, but there is not automatic stop to TissueCyte if it is mid-scan.
* High baseplate temperature and/or associated error warnings.
 * This should report an error on the laser unit. In this event, check the cooling system.
* Coolant temperatures more than 0.5°C from the recommended 20°C.
 * Check the level of coolant to make sure there is enough.

## Maintenance procedures

### Cooling system

To prevent issues with low coolant level, which can be seriously damaging to the laser, it is recommended to periodically top up the coolant level. TissueCyte is a very demanding system and so it can become very hot and start causing issues if cooling procedures are interrupted.

It is also recommended to clear out the air filters to the side of the cooling unit. The filter can be easily removed by unscrewing the panel on the side of the unit and running the filter under water, or using a vacuum to clear out dust. It is recommended to clear out the filter every 3 months.

### Laser unit

There is an air filter on the bottom of the laser control unit which should be cleared every 6 months. The panel at the front can be unscrewed and the filter can be cleaned with a vacuum or with a brush. Water should not be used on this filter!

To reduce the total run time, and thus the demand on the laser, the laser should be turned onto standby when not in use.

A wavelength sweep should be performed on the laser to ensure the laser can maintain the correct power across the range of wavelengths. This can be accomplished by connecting the laser to a computer and using the Chameleon GUI software. Navigate to the _Tune_ tab and chose the step value as 20 nm with a minimum and maximum wavelength sweep of 680 nm and 1080 nm respectively. Set the tune time to 30 seconds, then click on _Sweep_ followed by _Record_. Leave the laser to perform the sweep for at least 1 hour.