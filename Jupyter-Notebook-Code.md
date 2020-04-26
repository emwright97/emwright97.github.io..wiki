import arcpy
arcpy.env.overwriteOutput = True

out_folder_path = "C:/Users/erika/OneDrive - The University of Colorado Denver/E8" 
out_name = "fGDB.gdb"
arcpy.CreateFileGDB_management(out_folder_path, out_name)

arcpy.env.workspace = "C:/Users/erika/OneDrive - The University of Colorado Denver/E8"
in_features = ['gadm36.shp']
out_location = '/fGDB.gdb'
arcpy.FeatureClassToGeodatabase_conversion(in_features, out_location)

selection = "{field} = '{val}'".format(field= 'GID_0', val= 'USA')# this extra step is to avoid errors reading field
usa = arcpy.SelectLayerByAttribute_management("/fGDB.gdb/gadm36_shp", "NEW_SELECTION",selection)
arcpy.CopyFeatures_management(usa, "/fGDB.gdb/usa")
print(arcpy.GetMessages())

arcpy.env.workspace = "C:/Users/erika/OneDrive - The University of Colorado Denver/E8"
inZoneData = "/fGDB.gdb/usa"
zoneField = "ID_2"
inValueRaster = "F182013.tif" 
outTable = "NTLCounties2.dbf"

arcpy.CheckOutExtension("Spatial")
from arcpy.sa import *

ntlZonalStatistics = ZonalStatisticsAsTable(inZoneData, zoneField, inValueRaster,outTable)

arcpy.env.workspace = "C:/Users/erika/OneDrive - The University of Colorado Denver/E8"
inZoneData = "/fGDB.gdb/usa"
zoneField = "ID_2"
inValueRaster = "GHS_POP.tif" 
outTable = "POPCounties.dbf"

arcpy.CheckOutExtension("Spatial")
from arcpy.sa import *

ntlZonalStatistics = ZonalStatisticsAsTable(inZoneData, zoneField, inValueRaster,outTable)