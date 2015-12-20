hier mal noch ein kurz zusammengehacktes beispiel, um einen Pin einzulesen, wenn man ihn zwischen GND und den Controller schaltet.

	const int T1 = 13;
	bool T1_down = 0; //Variable to get the Edge of the signal.

	void setup() {
	  //set Pin as input                
	  pinMode(T1, INPUT);    
	  //activate Pullup
	  digitalWrite(T1, HIGH); 
	}

	// the loop routine runs over and over again forever:
	void loop() {
	  //read Pin. negate with ! to get the pushed State
	  //T1 pushed --> connection between Pin and GND --> State is 0. T 
	  //T1 not pushed --> Pin is floating, pulled aganist 3.3V(Pullup) --> State is 1
	  bool T1pushed = !digitalRead(T1);
	  //Find the positive Edge
	  if(T1_down == 0 && T1pushed == 1)
	  {
	    //T1 pushed but not yet recognized by the Program
	    T1_down = 1;
	    doSomething();  
	  }
	  else if(T1_down == 1 && T1pushed == 0)
	  {
	    //T1 released but not yet recognized by the Program  
	    T1_down = 0;
	    doSomethingElse();
	  }
	}

Wenn die Events dann mehrmals auftreten kann ich dir die Bounce library empfehlen. Die regelt die Entprellung von Tastern.
http://playground.arduino.cc/Code/Bounce
--> Hintergrund ist, dass ein Taster wenn man ihn drückt ein wenig nachschwingt (Wie wenn du etwas fallen lässt und es nochmal ein wenig hochspringt.) Das kriegt man als Mensch nur beim Hüpfball mit aber der Controller mit ein paar MHz Abtastrate kann das messen. --> du hast also mehrere dicht aufeinanderfolgende Flanken. 

Hier ist ein Schönes bild dazu:
https://camo.githubusercontent.com/f09ca782a96c8dbbfebb4aa232181b91457d224e/68747470733a2f2f7261772e6769746875622e636f6d2f74686f6d617366726564657269636b732f426f756e63652d41726475696e6f2d576972696e672f6d61737465722f426f756e63795377697463685f737461626c652e706e67

bzw. auf der Seite ist es auch nochmal erklärt:
https://github.com/thomasfredericks/Bounce2/wiki
Da ist auch das Bild her.

Diese kann man mit der Bounce Library recht gut wegfiltern, so dass man nur die tatsächlichen Benutzereingaben bekommt. Typische Filterwerte sind z.B. 5-10ms da ist es recht unrealistisch dass ein Benutzer die Tasten in dieser Frequenz drückt.