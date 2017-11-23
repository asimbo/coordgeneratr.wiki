Welcome to the coordgeneratr wiki!

# # I will provide more information about my first r package here. 

The package generates random number of coordinates within a geographic bounding box using OpenStreetMap. The function generate_coordinates takes in three parameter.

**area**  - 
character value
The place where you want to sample points from. The bounding box is then used to create a sampling frame. The most idea points to choose are area shapes like polygons already captured by OpenStreetMap. Examples of ideal points include schools, wards, surburbs,city, provincial and national boundaries. 

**country**  
character value
A country name that is used to ensure accuracy of the locations.

**nsamples** 
integer values
The number of samples to be created. Default is 10.
