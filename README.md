// 1. Put all your wrong button IDs inside this list (array)
var wrongButtons = ["wrongBtn1", "wrongBtn2", "wrongBtn3", "wrongBtn4", "wrongBtn5", "wrongBtn6", "wrongBtn7", "wrongBtn8", "wrongBtn9","wrongBtn10", "wrongBtn11", "wrongBtn12", "wrongBtn13", "wrongBtn14", "wrongBtn15", "wrongBtn16", "wrongBtn17", "wrongBtn18", "wrongBtn19","wrongBtn20", "wrongBtn21", "wrongBtn22", "wrongBtn23", "wrongBtn24", "wrongBtn25", "wrongBtn25", "wrongBtn26", "wrongBtn27", "wrongBtn28", "wrongBtn29", "wrongBtn30", "wrongBtn31", "wrongBtn32", "wrongBtn33"];

// 2. THE LOOP: This repeats for every button in your list
for (var i = 0; i < wrongButtons.length; i++) {
  
  onEvent(wrongButtons[i], "click", function(event) {
    
    // 3. THE IF STATEMENT: Check if they clicked a wrong button
    if (event.targetId == "wrongBtn1" || event.targetId == "wrongBtn2" || event.targetId == "wrongBtn3" || event.targetId == "wrongBtn4" || event.targetId =="wrongBtn5" || event.targetId == "wrongBtn6" || event.targetId == "wrongBtn7" || event.targetId =="wrongBtn8" || event.targetId == "wrongBtn9" || event.targetId == "wrongBtn10" || event.targetId == "wrongBtn11" || event.targetId == "wrongBtn12" || event.targetId == "wrongBtn13" || event.targetId == "wrongBtn14" || event.targetId == "wrongBtn15" || event.targetId == "wrongBtn16" || event.targetId == "wrongBtn17" || event.targetId == "wrongBtn18" || event.targetId == "wrongBtn19" || event.targetId == "wrongBtn20" || event.targetId == "wrongBtn21" || event.targetId == "wrongBtn22" || event.targetId == "wrongBtn23" || event.targetId == "wrongBtn24" ||event.targetId == "wrongBtn25" || event.targetId == "wrongBtn26" || event.targetId =="wrongBtn27" || event.targetId == "wrongBtn28" || event.targetId =="wrongBtn29" || event.targetId == "wrongBtn30" || event.targetId == "wrongBtn31" || event.targetId == "wrongBtn32" || event.targetId == "wrongBtn33") {
      
      // Go back to the starter screen
      setScreen("starterScreen");
      
    }
  });
}


onEvent("Sonicbutton", "click", function( ) {
  setScreen("Screen2");
});
onEvent("Shadowbutton", "click", function( ) {
  setScreen("Screen3");
});
onEvent("Metalbutton", "click", function( ) {
  setScreen("Screen4");
});
onEvent("Silverbutton", "click", function( ) {
  setScreen("Screen5");
});
onEvent("Infinitebutton", "click", function( ) {
  setScreen("Screen6");
});
onEvent("Peterbutton", "click", function( ) {
  setScreen("Screen7");
});
onEvent("Atembutton", "click", function( ) {
  setScreen("Screen8");
});
onEvent("Yujirobutton", "click", function( ) {
  setScreen("Screen9");
});
onEvent("Omnibutton", "click", function( ) {
  setScreen("Screen10");
});
onEvent("Vergilbutton", "click", function( ) {
  setScreen("Screen11");
});
onEvent("Nerosbutton", "click", function( ) {
  setScreen("screen32");
});
onEvent("Dantebutton", "click", function( ) {
  setScreen("screen31");
});
onEvent("Raidenbutton", "click", function( ) {
  setScreen("Screen12");
});
onEvent("Optimusbutton", "click", function( ) {
  setScreen("Screen13");
});
onEvent("Inkbutton", "click", function( ) {
  setScreen("Screen14");
});
onEvent("Againbutton", "click", function( ) {
  setScreen("screen15");
});
onEvent("Probutton", "click", function( ) {
  setScreen("screen16");
});
onEvent("Darkbutton", "click", function( ) {
  setScreen("screen17");
});
onEvent("GodButton", "click", function( ) {
  setScreen("EndScreen");
});
onEvent("Endbutton", "click", function( ) {
  setScreen("starterScreen");
});
onEvent("Timebutton", "click", function( ) {
  setScreen("screen18");
});
onEvent("Spacebutton", "click", function( ) {
  setScreen("screen19");
});
onEvent("Crozmabutton", "click", function( ) {
  setScreen("screen20");
});
onEvent("Zerobutton", "click", function( ) {
  setScreen("screen22");
});
onEvent("Goatbutton", "click", function( ) {
  setScreen("screen33");
});
onEvent("Fredbearbutton", "click", function( ) {
  setScreen("screen34");
});
onEvent("Foxybutton", "click", function( ) {
  setScreen("screen35");
});
onEvent("Alphabutton", "click", function( ) {
  setScreen("screen22");
});
onEvent("Stellebutton", "click", function( ) {
  setScreen("screen30");
});
onEvent("Silversbutton", "click", function( ) {
  setScreen("screen25");
});
onEvent("Zanisbutton", "click", function( ) {
  setScreen("screen26");
});
onEvent("Texasbutton", "click", function( ) {
  setScreen("screen24");
});
onEvent("Lappbutton", "click", function( ) {
  setScreen("End2");
});
onEvent("Returnbutton2", "click", function( ) {
  setScreen("starterScreen");
});
onEvent("Pikachubutton", "click", function( ) {
  setScreen("screen1");
});
onEvent("Zbutton", "click", function( ) {
  setScreen("screen22");
});
onEvent("Sbutton", "click", function( ) {
  setScreen("screen22");
});
onEvent("Raybutton", "click", function( ) {
  setScreen("screen27");
});
onEvent("backbackbutton", "click", function( ) {
  setScreen("Screen10");
});
onEvent("backbackbackbutton", "click", function( ) {
  setScreen("Screen10");
});
onEvent("Freddybutton", "click", function( ) {
  setScreen("screen40");
});
onEvent("Startbutton", "click", function( ) {
  setScreen("starterScreen");
});
if ("quoteOutput1" == "Sonicbutton") {
  setText("quoteOutput1", "You're to slow");
} else {
  setText("quoteOutput1", "Show remorse, Eggman? if you played nice, I wouldn't have to break all your toys");
}
if ("quoteOutput2" == "Shadowbutton") {
  setText("quoteOutut2", "text");
} else {
  setText("quoteOutut2", "If the world chooses to become my enemy, I will fight like I always have!");
}
if ("quoteOutput" == "Metalbutton") {
  setText("qupteOutput3", "See me as I am! No longer afrid of anything!");
} else {
  setText("qupteOutput3", "Hue hue hue");
}
if ("quoteOutput" == "Silverbutton") {
  setText("quoteIOutut4", "I'll change the past and save the world!");
} else {
  setText("quoteIOutut4", "To kill someone to save the world, is that really the right thing to do?");
}
if ("quoteOutput" == "Infinitebutton"){
  setText("quoteOutput5", "you can call me Infinite");
} else {
  setText("quoteOutput5", "Are you going to fight and die here? Or run away in fear... again?");
}
if ("quoteOutput" == "Atembutton"){
  setText("quoteOutput6", "I summon the winged dragon of Ra");
} else {
  setText("quoteOutput6", "It's time to Duel!");
}
if ("quoteOutput7" == "Vergilbutton"){
  setText("quoteOutput7", "If our positions were switched, would our fates be different?");
} else {
  setText("quoteOutput7", "This is Power!");
}
if ("quoteOutput8" == "Raidenbutton"){
  setText("quoteOutput8", "My blade is a tool for Justice");
} else {
  setText("quoteOutput8", "I said my sword was a tool of justice. Not used in anger. Not used for vengeance. But now... Now I'm not so sure. And besides, this isn't my sword");
}
if ("quoteOutput9" == "Yujirobutton"){
  setText("quoteOutput9", "");
} else{
  setText("quoteOutput9", "You don't train to be better than others. You train to be untouchable by yesterday's version of yourself.");
}
if ("quoteOutput10" =="Peterbutton"){
  setText("quoteOutput10", "I'm Spider-Man");
} else{
  setText("quoteOutput10", "Anyone can win a fight when the odds are easy! It's when the going's tough—when there seems to be no chance—that's when it counts.");
}
if ("quoteOutput11" == "Optibutton"){
  setText("quoteOutput11", "I am Optimus Prime leader of the Autobots");
} else {
  setText("quoteOutput11", "Freedom is the right of all sentient beings.");
}
if ("quoteOutput12" == "Inkbutton"){
  setText ("quoteOutput12", "A voice... a soul. The ink's in stone, it whispers your secrets. Who are you? Tell me your sweet name, that I may devour it.");
} else{
  setText("quoteOutput12", "This realm is mine. You were born from it. You belong to it. You cannot hide forever. I will find you in the deep");
}
if ("quoteOutput13" == "screen13") {
  setText("quoteOutput13", "Oh, Brother. You cut off your own son's arm, and you still lost");
} else {
  setText("quoteOutput13", "What the hell is this?");
}
if ("quoteOutput14" == "screen32") {
  setText("quoteOutput14", "Cmon!");
} else {
  setText("quoteOutput14", "Didn't your mother ever teach you that's it's not nice to steal?");
}
if ("quoteOutput15" == "screen1"){
  setText ("quoteOutput15", "Pika-Pika");
} else{
  setText("quoteOutput15", "Pikachu");
}

