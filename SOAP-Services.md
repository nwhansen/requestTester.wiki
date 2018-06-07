While this is not a soap tester it can be used to mock out soap endpoints the main trick is to create a mock WSDL that the soap utilities can validate against

The first step to test soap is to get the WSDL file that the automated systems usually retrieve to validate against. This can be done via calling the `download` operation.

For example you could call: (I picked a random publicly accessible soap service)
`java -jar requestTester.jar -d 200 wsdl http://www.nims.nl/soap/oms.wsdl --mime-type soap`

This will create a file on disk that contains the content of the WSDL referenced.

----
Soap basics note: The soap protocol has some very important properties there is a section call port, this defines where the client should make their request this means that while the url for the wsdl was at the server nims.nl the actual service is hosted at myoms.net. Meaning that if you just serve the WSDL as it was download the client will redirect away from the tester, preventing further capture of the requests. 

----

Usually the next step is to edit the tag `soap:action` which has a location attribute. Modifying that to point to a localhost (or where ever request tester is hosted) will allow the soap client to make the follow up request to the tester instead of the real soap service.

From there you can use files on the disk to manage further responses. 