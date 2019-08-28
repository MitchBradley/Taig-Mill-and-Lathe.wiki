# Consew Motors for Taig Spindles

Consew and similar sewing machine motors are popular as spindle motor upgrades for Taigs.  They can be purchased on Amazon and other places for less that $150.

<img src="https://images-na.ssl-images-amazon.com/images/I/51ERTkn%2BXaL.jpg" alt="Consew Motor" width="200"/>

You can replace the foot pedal with a potentiometer but you must be careful of the wiring because the Consew speed control input is not ground-referenced, but rather is riding on a DC potential of about 160V.  The voltage **between** the control leads ranges from 1.7V (motor off) to 4.8V (motor fully on), but the common mode voltage is 160V.  This means that you **must** use a galvanically-isolated interface between your machine controller and the Consew control box.

## Options for speed control isolation

### Gecko Opto-isolated 0-10V Analog Output
Add information
### Commercial Signal Isolator Board
The KBSI-240D signal isolator board is popular for this purpose. It is adjustable gain so it is easy to configure for the voltage range that the Consew control needs.  It can often be found used on eBay for about $35 or less. The only disadvantages are that you need space for it (about 1.5" x 5" x 3") in a well-protected (to keep fingers away from high voltages) box, and it requires a 120VAC supply.

### Homebrew Optoisolator Circuit
<img src="https://scontent-lax3-1.xx.fbcdn.net/v/t1.0-9/52033964_2166854750040573_8115111071070552064_n.jpg?_nc_cat=102&_nc_oc=AQlYt2JbX8e6OdCDR9HzmvcslJYq3lxkCcPG0vz7S74LZCGRNKtg2lyQ4ggVVetLnWk&_nc_ht=scontent-lax3-1.xx&oh=cb2a3a06d760fbf123fea134309c9391&oe=5E03D495" width="300"/>