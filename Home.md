Usage: If a starting location (GPS coordinates) is known, this method can be iteratively looped to know the future
Assuming that the last GPS location is available (for example, before entering a tunnel), the successive location can be iterated and projected to an offline map using only a Magnetometer and Hall sensor. The magnetometer will be used to determine the orientation\direction of the ego vehicle and the Hall sensor can be used to calculate the distance traveled. 
Now in order to impose the distance and angle information, Latitude and Longitude information are difficult to use, so I have used the UTM coordinate. This is helpful as the distance I am getting in real time can be imposed and projected to the map to know the exact location of the ego vehicle.
The sensor reading is first converted to UTM distance, then the GPS coordinates are updated based on the UTM distance. 


Version: 1.0, Date: 25 December 2022

Owner: Arnab Mitra

Contact: papan.mitra.2121@gmail.com
