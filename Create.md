# How to create Sound Sets

1. Set up the file structure for the Sound Set
```bash
├───Sounds
│   └───SoundSetName
│       ├───dest
│       ├───extra
│       ├───info
│       ├───operators
|       ├───stations       
│       └───defaults.txt       
└───UI
```

2. Put the required sound files in the info folder as shown

```bash
├───info
│       And.mp3
│       CallingAt.mp3
│       NextStation.mp3
│       Only.mp3
│       ServiceTo.mp3
│       Terminate.mp3
│       ThisIs.mp3
│       Welcome.mp3
```

3. Put the rest of the sound files in their corresponding folders

Stations go in stations  

Destinations go in dest

Operators go in operators

Extra sound files go in extra

4. Set up defaults.txt This should be a text file shown above in the folders. It MUST have the file name "defaults.txt". It MUST include a json dictionary with the following keys and the variable type in brackets: MainStations (list), Operator (string), Station (string), Destination (string), Origin (string), Keybinds (List in the form ["a", "b", "c"] where a & b are door keybinds and c is the extras keybind. An example of a defaults.txt file can be found in the base sound folder that came with the software if you need help creating your own.)

5. Put the folder with the same name as your sound set into the 'Sounds' folder.

6. Run the program and select your soundset from the dropdown

7. Success