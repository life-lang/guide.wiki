
At root of the project:

* Root_of_MyProject/
    * LICENSE/
    * bin/
    * conf/
    * docs/
    * src/
        * main/
            * life/
        * tests/
            * stress/
            * ui/

Deep into (1):

* Root_of_MyProject/
    * ...
    * src/
        * main/
            * life/
                * org.mycompany/
                    * mysystem/
                        * subsystemA/
                            * module1/
                                * ...
                            * module2/
                                * ...
                        * subsystemB/
                            * ...
        * tests/
            * ...

Deep into (2):

* Root_of_MyProject/
    * ...
    * src/
        * main/
            * life/
                * org.mycompany/
                    * mysystem/
                        * subsystemA/
                            * module1/
                                * dmodel/
                                * stechnical/
                            * module2/
                                * dmodel/
                                * stechnical/
                        * subsystemB/
                            * ...
        * tests/
            * ...

Deep into (3):

* Root_of_MyProject/
    * ...
    * src/
        * main/
            * life/
                * org.mycompany/
                    * mysystem/
                        * subsystemA/
                            * module1/
                                * dmodel/
                                    * actors/
                                    * entities/
                                    * processes/
                                    * rules/
                                    * specs/
                                * stechnical/
                                    * communication/
                                        * endpoints/
                                            * com/
                                            * corba/
                                            * dcom/
                                            * ejbs/
                                            * plainfiles/
                                            * servlets/
                                            * webservices/
                                    * persistence/
                                        * orm/
                                            * mapped_entities/
                                        * formats_and_layouts/
                                            * csv/
                                            * txt/
                                            * xml/
                                        * storage/
                            * module2/
                                * ...
                        * subsystemB/
                            * ...
        * tests/
            * ...

You can use the following shell script ;)

```
#!/bin/bash

myrootproject = MyRootProject
mycompany     = org.mycompany
mysystem      = mysystem1

# Creating generic project-directory-structure:
mkdir $myrootproject/
mkdir $myrootproject/LICENSE/
mkdir $myrootproject/bin/
mkdir $myrootproject/conf/
mkdir $myrootproject/docs/
mkdir $myrootproject/src/
mkdir $myrootproject/src/main/
mkdir $myrootproject/src/main/life/
mkdir $myrootproject/src/tests/
mkdir $myrootproject/src/tests/stress/
mkdir $myrootproject/src/tests/ui/

# Creating Life-approach project-directory-structure:
mkdir $myrootproject/src/main/life/
mkdir $myrootproject/src/main/life/$mycompany/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/dmodel/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/dmodel/actors/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/dmodel/entities/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/dmodel/processes/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/dmodel/rules/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/dmodel/specs/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/com/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/corba/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/dcom/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/ejbs/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/plainfiles/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/servlets/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/communication/endpoints/webservices/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/orm/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/orm/mapped_entities/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/formats_and_layouts/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/formats_and_layouts/csv/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/formats_and_layouts/txt/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/formats_and_layouts/xml/
mkdir $myrootproject/src/main/life/$mycompany/$mysystem/stechnical/persistence/storage/
```
