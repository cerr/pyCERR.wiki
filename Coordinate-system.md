## CERR virtual coordinates for scan
3D volume for a scan series imported to `planC `can be accessed by in the form of a 3D numpy array as follows:
````
scanArray3M = planC.scan[scanNum].getScanArray()
````

The 1st dimension of scanArray3M corresponds to rows of the scan and their direction cosine matches the `LPS` coordinate system row direction cosine (e.g. first 3 elements of `ImageOrientationPatient (0020,0037)` DICOM tag)
The 2nd dimension corresponds to the columns of the scan and their direction cosine matches `LPS` system column direction cosine (e.g. last 3 elements of `ImageOrientationPatient (0020,0037)` DICOM tag)
The 3rd dimension of scanArray3M corresponds to the slices of the scan. Slices of `scanArray` are sorted in the reverse order of dot product between `ImagePositionPatient` and `sliceNormal`, where `ImagePositionPatient` is the `(x,y,z)` coordinates in LPS coordinate system of top left voxel of the slice and `sliceNormal` is the cross product between row and column direction cosines.

The orientation of rows, cols, slcs of scanArray along patient anatomy can be obtained as follows:
````
planC.scan[0].getScanOrientation()
````
The getScanOrientation routine returns a three character string with the 1st character corresponding to the direction of columns, 2nd corresponding to the direction of rows and the 3rd corresponding to the direction of slices.

CERR assigns virtual coordinates to `scanArray` such that `x` increases along columns, `y` decreases along rows and `z` increases along slices. The physical “virtual” coordinates of scanArray can be accessed by
````
xV, yV, zV = planC.scan[scanNum]. getScanXYZVals ()
````


#### How to convert `DICOM (row,col,slice)` to `CERR (cerrX, cerrY, cerrZ)`
The transformation matrix between `CERR (cerrX, cerrY, cerrZ)` coordinates and `DICOM (row,col,slice)` is stored under
````
planC.scan[scanNum]. Image2VirtualPhysicalTransM
````

#### How to convert `CERR (cerrX, cerrY, cerrZ)` to `DICOM (dicomX, dicomY, dicomZ)`
The transformation matrix between `CERR (cerrX, cerrY, cerrZ)` coordinates and `DICOM (row,col,slice)` is stored under
````
planC.scan[scanNum].cerrToDcmTransM
````

#### How to convert `DICOM (row,col,slice)` to `DICOM (x,y,z)`
The transformation matrix between `DICOM (x,y,z)` coordinates and `DICOM (row,col,slice)` is stored under
`planC.scan[scanNum]. Image2PhysicalTransM`. It is constructed based https://nipy.org/nibabel/dicom/dicom_orientation.html


## Virtual coordinate system for child objects

Various objects associated to a scan such as Segmentation, RT-dose follow their parent scan's virtual coordinates.

For example, the radiotherapy dose matrix and its corresponding physical "virtual" grid can be accessed as 
````
doseArray = planC.dose[doseNum].doseArray
xDoseV, yDoseV, zDoseV = planC.dose[doseNum].getDoseXYZVals()
````

`planC.scan[scanNum].cerrToDcmTransM` can be used to obtain corresponding `DICOM (x, y, z)` for this dose, where `scanNum` is the parent scan of `doseNum`.

