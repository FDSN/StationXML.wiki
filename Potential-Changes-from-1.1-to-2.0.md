### Breaking or otherwise significant changes that are being considered for the 1.1 to 2.0 revision of StationXML.

1. Revise range of latitude and longitude to allow north pole, latitude=90, and disallow longitude=-180, prefer 180. 
See [issue #40](https://github.com/FDSN/StationXML/issues/40) 

2. Require timezone to be present and set to 'Z' in ISO times. 
See [pull request #12](https://github.com/FDSN/StationXML/pull/12) 
and [issue #105](https://github.com/FDSN/StationXML/issues/105)

3. Remove `<Type>` element within Channel. 
See [issue #44](https://github.com/FDSN/StationXML/issues/44) 

4. Use `Source` or `Sender` but not both. 
See [issue #134](https://github.com/FDSN/StationXML/issues/134)

