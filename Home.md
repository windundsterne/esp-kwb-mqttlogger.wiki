Anbei eine kleine Übersicht der Control und Sense Inhalte eine KWB Easyfire: 




Contol:
     Kessel.Pumpepuffer = getbit(anData, 2, 7);
      Kessel.Zuendung = getbit(anData, 16, 2);
      Kessel.KeineStoerung = getbit(anData, 3, 0);
      Kessel.Reinigung = getbit(anData, 3, 7);
      Kessel.Drehrost = getbit(anData, 3, 6);
      Kessel.Raumaustragung = getbit(anData, 9, 2);
      Kessel.RLAVentil = getbit(anData, 2, 3);
      Kessel.Hauptantrieb = getval2(anData, 12, 2, 10, 0);
      Kessel.Hauptantriebtakt = getval2(anData, 10, 2, 10, 0);

     Saugturbine: (Control) getbit(anData, 9, 5)
     Drehung Saugschlauch links (Control): getbit(anData, 4, 3)
     Drehung Saugschlauch rechts (Control): getbit(anData, 4, 1)


Sense: 
      Kessel.photo =  getval2(anData, 32, 2, 0.1, 1);
      Kessel.Kesseltemperatur = getval2(anData, 12, 2, 0.1, 1);
      Kessel.Rauchgastemperatur = getval2(anData, 20, 2, 0.1, 1);
      Kessel.Proztemperatur = getval2(anData, 22, 2, 0.1, 1);
      Kessel.Unterdruck = getval2(anData, 34, 2, 0.1, 1);
      Kessel.Saugzug = getval2(anData, 69, 2, 0.6, 0);
      Kessel.Geblaese = getval2(anData, 71, 2, 0.6, 0);
      Kessel.ext = getbit(anData, 4, 7);
      Kessel.Hauptantriebimpuls = getbit(anData, 3, 7);

      Aussentemperatur : (Sense) getval2(anData, 18, 2, 0.1, 1)


