\*\& Report ZBDC\_PROJECT

\*\&---------------------------------------------------------------------\*

\*\&

\*\&---------------------------------------------------------------------\*

REPORT ZBDC\_PROJECT.

SELECTION-SCREEN BEGIN OF BLOCK B1 WITH FRAME TITLE text-005.

PARAMETERS:

&nbsp; p\_r1 RADIOBUTTON GROUP r5,

&nbsp; p\_r2 RADIOBUTTON GROUP r5,

&nbsp; p\_r3 RADIOBUTTON GROUP r5,

&nbsp; P\_R4 RADIOBUTTON GROUP r5.

SELECTION-SCREEN END OF BLOCK B1.



START-OF-SELECTION.



&nbsp; IF p\_r1 = 'X'.

&nbsp;   SUBMIT zmaterial\_bdc\_session VIA SELECTION-SCREEN.

&nbsp;   LEAVE PROGRAM.

&nbsp; ELSEIF p\_r2 = 'X'.

&nbsp;   CALL TRANSACTION 'LSMW'.

&nbsp; ELSEIF p\_r3 = 'X'.

&nbsp;   SUBMIT zak\_bdc\_29 VIA SELECTION-SCREEN.

&nbsp;   LEAVE PROGRAM.

&nbsp;   ELSEIF P\_R4 = 'X'.

&nbsp;   SUBMIT ZBDC\_BAPI VIA SELECTION-SCREEN.

&nbsp;   LEAVE PROGRAM.

&nbsp; ENDIF.





**SESSION METHOD BDC**



\*\*\&---------------------------------------------------------------------\*

\*\*\& Report ZMATERIAL\_BDC\_SESSION

\*\*\&---------------------------------------------------------------------\*

\*\*\&

\*\*\&---------------------------------------------------------------------\*

\*REPORT zmaterial\_bdc\_session.

\*

\*

\*

\*SELECTION-SCREEN BEGIN OF BLOCK s1 WITH FRAME TITLE TEXT-004.

\*  PARAMETERS : f\_file TYPE localfile.

\*SELECTION-SCREEN END OF BLOCK s1.

\*DATA: lv\_file TYPE string.

\*DATA: lv\_mode TYPE c.

\*DATA: lv\_update TYPE c.

\*

\*

\*TYPES : BEGIN OF str1 ,

\*          studid   TYPE zstud\_id,

\*          studname TYPE zstudname,

\*          branch   TYPE zbranch,

\*        END OF str1.

\*

\*DATA: int1 TYPE TABLE OF str1.

\*DATA: wa1 TYPE str1.

\*DATA: lt\_BDCDATA TYPE TABLE OF  bdcdata.

\*DATA: ls\_BDCDATA TYPE  bdcdata.

\*

\*AT SELECTION-SCREEN ON VALUE-REQUEST FOR f\_file.

\*

\*  CALL FUNCTION 'F4\_FILENAME'

\*    EXPORTING

\*      program\_name  = syst-cprog

\*      dynpro\_number = syst-dynnr

\*      field\_name    = ' '

\*    IMPORTING

\*      file\_name     = f\_file.

\*

\*

\*START-OF-SELECTION.

\*  lv\_file = f\_file .

\*

\*  CALL FUNCTION 'GUI\_UPLOAD'

\*    EXPORTING

\*      filename                = lv\_file

\*      filetype                = 'ASC'

\*      has\_field\_separator     = 'X'

\*    TABLES

\*      data\_tab                = int1

\*    EXCEPTIONS

\*      file\_open\_error         = 1

\*      file\_read\_error         = 2

\*      no\_batch                = 3

\*      gui\_refuse\_filetransfer = 4

\*      invalid\_type            = 5

\*      no\_authority            = 6

\*      unknown\_error           = 7

\*      bad\_data\_format         = 8

\*      header\_not\_allowed      = 9

\*      separator\_not\_allowed   = 10

\*      header\_too\_long         = 11

\*      unknown\_dp\_error        = 12

\*      access\_denied           = 13

\*      dp\_out\_of\_memory        = 14

\*      disk\_full               = 15

\*      dp\_timeout              = 16

\*      OTHERS                  = 17.

\*  IF sy-subrc <> 0.

\*\* Implement suitable error handling here

\*  ENDIF.

\*

\*  DATA: BEGIN OF record,

\*\* data element:

\*          viewname\_001(030),

\*\* data element: VIM\_LTD\_NO

\*          ltd\_dta\_no\_002(001),

\*\* data element: ZSTUD\_ID

\*          stud\_id\_01\_003(010),

\*\* data element: ZSTUDNAME

\*          studname\_01\_004(020),

\*\* data element: ZBRANCH

\*          branch\_01\_005(015),

\*        END OF record.

\*

\*

\*  CALL FUNCTION 'BDC\_OPEN\_GROUP'

\*    EXPORTING

\*      client              = sy-mandt

\*\*     DEST                = FILLER8

\*      group               = 'SM30\_GRP'

\*      holddate            = sy-datum

\*      keep                = 'X'

\*      user                = sy-uname

\*    EXCEPTIONS

\*      client\_invalid      = 1

\*      destination\_invalid = 2

\*      group\_invalid       = 3

\*      group\_is\_locked     = 4

\*      holddate\_invalid    = 5

\*      internal\_error      = 6

\*      queue\_error         = 7

\*      running             = 8

\*      system\_lock\_error   = 9

\*      user\_invalid        = 10

\*      OTHERS              = 11.

\*  IF sy-subrc <> 0.

\*\* Implement suitable error handling here

\*  ENDIF.

\*\*

\*

\*

\*  LOOP AT int1 INTO wa1.

\*    REFRESH lt\_bdcdata.

\*

\*    PERFORM bdc\_dynpro      USING 'SAPMSVMA' '0100'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'VIEWNAME'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=UPD'.

\*    PERFORM bdc\_field       USING 'VIEWNAME' 'ZSTDU\_25'.

\*\*                              record-VIEWNAME\_001.

\*    PERFORM bdc\_field       USING 'VIMDYNFLDS-LTD\_DTA\_NO' 'X'.

\*\*                              record-LTD\_DTA\_NO\_002.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-STUDNAME(01)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=NEWL'.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-BRANCH(01)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=SAVE'.

\*    PERFORM bdc\_field       USING 'ZSTDU\_25-STUD\_ID(01)'

\*                                  wa1-studid.

\*    PERFORM bdc\_field       USING 'ZSTDU\_25-STUDNAME(01)'

\*                                  wa1-studname.

\*    PERFORM bdc\_field       USING 'ZSTDU\_25-BRANCH(01)'

\*                                  wa1-branch.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-STUD\_ID(02)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=BACK'.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-STUD\_ID(02)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=BACK'.

\*    PERFORM bdc\_dynpro      USING 'SAPMSVMA' '0100'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '/EBACK'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'VIEWNAME'.

\*

\*\*    CALL TRANSACTION 'SM30' USING lt\_bdcdata MODE lv\_mode UPDATE lv\_update .

\*

\*

\*    CALL FUNCTION 'BDC\_INSERT'

\*      EXPORTING

\*        tcode            = 'SM30'

\*\*       POST\_LOCAL       = NOVBLOCAL

\*\*       PRINTING         = NOPRINT

\*\*       SIMUBATCH        = ' '

\*\*       CTUPARAMS        = ' '

\*      TABLES

\*        dynprotab        = lt\_bdcdata

\*      EXCEPTIONS

\*        internal\_error   = 1

\*        not\_open         = 2

\*        queue\_error      = 3

\*        tcode\_invalid    = 4

\*        printing\_invalid = 5

\*        posting\_invalid  = 6

\*        OTHERS           = 7.

\*    IF sy-subrc <> 0.

\*\* Implement suitable error handling here

\*    ENDIF.

\*

\*    IF sy-subrc = 0.

\*      WRITE : / 'RECORD INSERTED SUCCEFULLY'.

\*    ELSE.

\*      WRITE :/ 'ERROR'.

\*    ENDIF.

\*

\*  ENDLOOP.

\*

\*  CALL FUNCTION 'BDC\_CLOSE\_GROUP'

\*    EXCEPTIONS

\*      not\_open    = 1

\*      queue\_error = 2

\*      OTHERS      = 3.

\*  IF sy-subrc <> 0.

\*\* Implement suitable error handling here

\*  ENDIF.

\*FORM bdc\_dynpro USING program dynpro.

\*  CLEAR ls\_BDCDATA.

\*  ls\_BDCDATA-program  = program.

\*  ls\_BDCDATA-dynpro   = dynpro.

\*  ls\_BDCDATA-dynbegin = 'X'.

\*  APPEND ls\_BDCDATA TO lt\_bdcdata.

\*ENDFORM.

\*

\*\*----------------------------------------------------------------------\*

\*\*        Insert field                                                  \*

\*\*----------------------------------------------------------------------\*

\*FORM bdc\_field USING fnam fval.

\*  CLEAR ls\_BDCDATA.

\*  ls\_BDCDATA-fnam = fnam.

\*  ls\_BDCDATA-fval = fval.

\*  APPEND ls\_BDCDATA TO lt\_bdcdata.

\*

\*ENDFORM.





**CALL TRANSACTION METHOD**



\*REPORT zak\_bdc\_29.

\*

\*

\*SELECTION-SCREEN BEGIN OF BLOCK s1 WITH FRAME TITLE TEXT-003.

\*  PARAMETERS : f\_file TYPE localfile.

\*SELECTION-SCREEN END OF BLOCK s1.

\*DATA: lv\_file TYPE string.

\*DATA: lv\_mode TYPE c.

\*DATA: lv\_update TYPE c.

\*

\*

\*TYPES : BEGIN OF str1 ,

\*          studid   TYPE zstud\_id,

\*          studname TYPE zstudname,

\*          branch   TYPE zbranch,

\*        END OF str1.

\*

\*DATA: int1 TYPE TABLE OF str1.

\*DATA: wa1 TYPE str1.

\*DATA: lt\_BDCDATA TYPE TABLE OF  bdcdata.

\*DATA: ls\_BDCDATA TYPE  bdcdata.

\*

\*AT SELECTION-SCREEN ON VALUE-REQUEST FOR f\_file.

\*

\*  CALL FUNCTION 'F4\_FILENAME'

\*    EXPORTING

\*      program\_name  = syst-cprog

\*      dynpro\_number = syst-dynnr

\*      field\_name    = ' '

\*    IMPORTING

\*      file\_name     = f\_file.

\*

\*

\*START-OF-SELECTION.

\*  lv\_file = f\_file .

\*

\*  CALL FUNCTION 'GUI\_UPLOAD'

\*    EXPORTING

\*      filename                = lv\_file

\*      filetype                = 'ASC'

\*      has\_field\_separator     = 'X'

\*    TABLES

\*      data\_tab                = int1

\*    EXCEPTIONS

\*      file\_open\_error         = 1

\*      file\_read\_error         = 2

\*      no\_batch                = 3

\*      gui\_refuse\_filetransfer = 4

\*      invalid\_type            = 5

\*      no\_authority            = 6

\*      unknown\_error           = 7

\*      bad\_data\_format         = 8

\*      header\_not\_allowed      = 9

\*      separator\_not\_allowed   = 10

\*      header\_too\_long         = 11

\*      unknown\_dp\_error        = 12

\*      access\_denied           = 13

\*      dp\_out\_of\_memory        = 14

\*      disk\_full               = 15

\*      dp\_timeout              = 16

\*      OTHERS                  = 17.

\*  IF sy-subrc <> 0.

\*\* Implement suitable error handling here

\*  ENDIF.

\*

\*  DATA: BEGIN OF record,

\*\* data element:

\*          viewname\_001(030),

\*\* data element: VIM\_LTD\_NO

\*          ltd\_dta\_no\_002(001),

\*\* data element: ZSTUD\_ID

\*          stud\_id\_01\_003(010),

\*\* data element: ZSTUDNAME

\*          studname\_01\_004(020),

\*\* data element: ZBRANCH

\*          branch\_01\_005(015),

\*        END OF record.

\*

\*  SELECTION-SCREEN BEGIN OF BLOCK b1 WITH FRAME TITLE TEXT-001.

\*    PARAMETERS : a RADIOBUTTON GROUP r1.

\*    PARAMETERS : n RADIOBUTTON GROUP r1.

\*    PARAMETERS : e RADIOBUTTON GROUP r1.

\*  SELECTION-SCREEN END OF BLOCK b1.

\*

\*  SELECTION-SCREEN BEGIN OF BLOCK b2 WITH FRAME TITLE TEXT-002.

\*    PARAMETERS : s RADIOBUTTON GROUP r2.

\*    PARAMETERS : as RADIOBUTTON GROUP r2.

\*    PARAMETERS : l RADIOBUTTON GROUP r2.

\*  SELECTION-SCREEN END OF BLOCK b2.

\*

\*  IF a = 'X'.

\*    lv\_mode = 'A'.

\*  ELSEIF n = 'X'.

\*    lv\_mode = 'N'.

\*  ELSEIF e = 'X'.

\*    lv\_mode = 'E'.

\*  ENDIF.

\*

\*  IF s = 'X'.

\*    lv\_update = 'S'.

\*  ELSEIF  as = 'X'.

\*    lv\_update = 'A'.

\*  ELSEIF l = 'X'.

\*    lv\_update = 'L'.

\*  ENDIF.

\*

\*

\*  LOOP AT int1 INTO wa1.

\*    REFRESH lt\_bdcdata.

\*

\*    PERFORM bdc\_dynpro      USING 'SAPMSVMA' '0100'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'VIEWNAME'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=UPD'.

\*    PERFORM bdc\_field       USING 'VIEWNAME' 'ZSTDU\_25'.

\*\*                              record-VIEWNAME\_001.

\*    PERFORM bdc\_field       USING 'VIMDYNFLDS-LTD\_DTA\_NO' 'X'.

\*\*                              record-LTD\_DTA\_NO\_002.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-STUDNAME(01)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=NEWL'.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-BRANCH(01)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=SAVE'.

\*    PERFORM bdc\_field       USING 'ZSTDU\_25-STUD\_ID(01)'

\*                                  wa1-studid.

\*    PERFORM bdc\_field       USING 'ZSTDU\_25-STUDNAME(01)'

\*                                  wa1-studname.

\*    PERFORM bdc\_field       USING 'ZSTDU\_25-BRANCH(01)'

\*                                  wa1-branch.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-STUD\_ID(02)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=BACK'.

\*    PERFORM bdc\_dynpro      USING 'SAPLZSTDU\_25' '0001'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'ZSTDU\_25-STUD\_ID(02)'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '=BACK'.

\*    PERFORM bdc\_dynpro      USING 'SAPMSVMA' '0100'.

\*    PERFORM bdc\_field       USING 'BDC\_OKCODE'

\*                                  '/EBACK'.

\*    PERFORM bdc\_field       USING 'BDC\_CURSOR'

\*                                  'VIEWNAME'.

\*

\*    CALL TRANSACTION 'SM30' USING lt\_bdcdata MODE lv\_mode UPDATE lv\_update .

\*

\*    IF sy-subrc = 0.

\*      WRITE : / 'RECORD INSERTED SUCCEFULLY'.

\*    ELSE.

\*      WRITE :/ 'ERROR'.

\*    ENDIF.

\*

\*  ENDLOOP.

\*FORM bdc\_dynpro USING program dynpro.

\*  CLEAR ls\_BDCDATA.

\*  ls\_BDCDATA-program  = program.

\*  ls\_BDCDATA-dynpro   = dynpro.

\*  ls\_BDCDATA-dynbegin = 'X'.

\*  APPEND ls\_BDCDATA TO lt\_bdcdata.

\*ENDFORM.

\*

\*\*----------------------------------------------------------------------\*

\*\*        Insert field                                                  \*

\*\*----------------------------------------------------------------------\*

\*FORM bdc\_field USING fnam fval.

\*  CLEAR ls\_BDCDATA.

\*  ls\_BDCDATA-fnam = fnam.

\*  ls\_BDCDATA-fval = fval.

\*  APPEND ls\_BDCDATA TO lt\_bdcdata.

\*

\*ENDFORM.

\*\*

\*\*

\*\*SELECTION-SCREEN BEGIN OF BLOCK B9 WITH FRAME TITLE text-005.

\*\*PARAMETERS:

\*\*  p\_r1 RADIOBUTTON GROUP r5,

\*\*  p\_r2 RADIOBUTTON GROUP r5,

\*\*  p\_r3 RADIOBUTTON GROUP r5,

\*\*  P\_R4 RADIOBUTTON GROUP r5.

\*\*SELECTION-SCREEN END OF BLOCK B9.

\*\*

\*\*START-OF-SELECTION.

\*\*

\*\*  IF p\_r1 = 'X'.

\*\*    SUBMIT zmaterial\_bdc\_session VIA SELECTION-SCREEN.

\*\*    LEAVE PROGRAM.

\*\*  ELSEIF p\_r2 = 'X'.

\*\*    CALL TRANSACTION 'LSMW'.

\*\*  ELSEIF p\_r3 = 'X'.

\*\*    SUBMIT zak\_bdc\_29 VIA SELECTION-SCREEN.

\*\*    LEAVE PROGRAM.

\*\*  ENDIF.



**USE OF BAPI FOR MATERIAL CREATION**



\*\&---------------------------------------------------------------------\*

\*\& Report ZBDC\_BAPI

\*\&---------------------------------------------------------------------\*

\*\&

\*\&---------------------------------------------------------------------\*

REPORT ZBDC\_BAPI.







SELECTION-SCREEN BEGIN OF BLOCK S1 WITH FRAME TITLE TEXT-003.

PARAMETERS : F\_FILE TYPE LOCALFILE.

&nbsp; SELECTION-SCREEN END OF BLOCK S1.

DATA: LV\_FILE TYPE STRING.

DATA : lt\_headdata type TABLE of BAPIMATHEAD.

DATA : ls\_headdata type  BAPIMATHEAD.

data: lt\_clientdata type table of BAPI\_MARA.

data: ls\_clientdata type  BAPI\_MARA.

data: lt\_clientdataX type table of BAPI\_MARAX.

data: ls\_clientdataX type  BAPI\_MARAX.

DATA:LT\_DESC TYPE TABLE OF BAPI\_MAKT .

DATA:LS\_DESC TYPE  BAPI\_MAKT .

DATA:LT\_RETURN TYPE TABLE OF BAPIRET2 .

DATA:LS\_RETURN TYPE  BAPIRET2 .





TYPES : BEGIN OF STR1 ,

&nbsp; MATNR TYPE MATNR,

&nbsp; MBRSH TYPE MBRSH,

&nbsp; MTART TYPE MTART,

&nbsp; MAKTX TYPE MAKTX,

&nbsp; MEINS TYPE MEINS,

&nbsp; END OF STR1.



&nbsp; DATA: INT1 TYPE TABLE OF STR1.

&nbsp; DATA: WA1 TYPE STR1.

&nbsp; data: lt\_BDCDATA type table of  BDCDATA.

&nbsp; data: ls\_BDCDATA type  BDCDATA.



AT SELECTION-SCREEN ON VALUE-REQUEST FOR F\_FILE.



&nbsp; CALL FUNCTION 'F4\_FILENAME'

&nbsp;  EXPORTING

&nbsp;    PROGRAM\_NAME        = SYST-CPROG

&nbsp;    DYNPRO\_NUMBER       = SYST-DYNNR

&nbsp;    FIELD\_NAME          = ' '

&nbsp;  IMPORTING

&nbsp;    FILE\_NAME           = F\_FILE

&nbsp;           .





&nbsp; START-OF-SELECTION.

&nbsp;LV\_FILE = F\_FILE .



&nbsp; CALL FUNCTION 'GUI\_UPLOAD'

&nbsp;   EXPORTING

&nbsp;     filename                      = LV\_FILE

&nbsp;    FILETYPE                      = 'ASC'

&nbsp;    HAS\_FIELD\_SEPARATOR           =  'X'

\*     HEADER\_LENGTH                 = 0

\*     READ\_BY\_LINE                  = 'X'

\*     DAT\_MODE                      = ' '

\*     CODEPAGE                      = ' '

\*     IGNORE\_CERR                   = ABAP\_TRUE

\*     REPLACEMENT                   = '#'

\*     CHECK\_BOM                     = ' '

\*     VIRUS\_SCAN\_PROFILE            =

\*     NO\_AUTH\_CHECK                 = ' '

\*   IMPORTING

\*     FILELENGTH                    =

\*     HEADER                        =

&nbsp;   tables

&nbsp;     data\_tab                      = INT1

\*   CHANGING

\*     ISSCANPERFORMED               = ' '

&nbsp;  EXCEPTIONS

&nbsp;    FILE\_OPEN\_ERROR               = 1

&nbsp;    FILE\_READ\_ERROR               = 2

&nbsp;    NO\_BATCH                      = 3

&nbsp;    GUI\_REFUSE\_FILETRANSFER       = 4

&nbsp;    INVALID\_TYPE                  = 5

&nbsp;    NO\_AUTHORITY                  = 6

&nbsp;    UNKNOWN\_ERROR                 = 7

&nbsp;    BAD\_DATA\_FORMAT               = 8

&nbsp;    HEADER\_NOT\_ALLOWED            = 9

&nbsp;    SEPARATOR\_NOT\_ALLOWED         = 10

&nbsp;    HEADER\_TOO\_LONG               = 11

&nbsp;    UNKNOWN\_DP\_ERROR              = 12

&nbsp;    ACCESS\_DENIED                 = 13

&nbsp;    DP\_OUT\_OF\_MEMORY              = 14

&nbsp;    DISK\_FULL                     = 15

&nbsp;    DP\_TIMEOUT                    = 16

&nbsp;    OTHERS                        = 17

&nbsp;           .

&nbsp; IF sy-subrc <> 0.

\* Implement suitable error handling here

&nbsp; ENDIF.



&nbsp; LOOP AT int1 into wa1.

&nbsp;   ls\_headdata-material = wa1-matnr.

&nbsp;   ls\_headdata-ind\_sector = wa1-mbrsh.

&nbsp;   ls\_headdata-MATL\_TYPE = wa1-mtart.

&nbsp;   ls\_headdata-BASIC\_VIEW = 'X'.





&nbsp;   ls\_clientdata-BASE\_UOM = wa1-meins.

&nbsp;   ls\_clientdataX-BASE\_UOM = 'X'.



&nbsp;   LS\_DESC-LANGU = SY-LANGU.

&nbsp;   LS\_DESC-MATL\_DESC = WA1-MAKTX.

&nbsp;   APPEND LS\_DESC TO LT\_DESC.



&nbsp; CALL FUNCTION 'BAPI\_MATERIAL\_SAVEDATA'

&nbsp;   EXPORTING

&nbsp;     headdata                    = lS\_headdata

&nbsp;    CLIENTDATA                  = LS\_CLIENTDATA

&nbsp;    CLIENTDATAX                 = LS\_CLIENTDATAX

\*     PLANTDATA                   =

\*     PLANTDATAX                  =

\*     FORECASTPARAMETERS          =

\*     FORECASTPARAMETERSX         =

\*     PLANNINGDATA                =

\*     PLANNINGDATAX               =

\*     STORAGELOCATIONDATA         =

\*     STORAGELOCATIONDATAX        =

\*     VALUATIONDATA               =

\*     VALUATIONDATAX              =

\*     WAREHOUSENUMBERDATA         =

\*     WAREHOUSENUMBERDATAX        =

\*     SALESDATA                   =

\*     SALESDATAX                  =

\*     STORAGETYPEDATA             =

\*     STORAGETYPEDATAX            =

\*     FLAG\_ONLINE                 = ' '

\*     FLAG\_CAD\_CALL               = ' '

\*     NO\_DEQUEUE                  = ' '

\*     NO\_ROLLBACK\_WORK            = ' '

\*     CLIENTDATACWM               =

\*     CLIENTDATACWMX              =

\*     VALUATIONDATACWM            =

\*     VALUATIONDATACWMX           =

\*     MATPLSTADATA                =

\*     MATPLSTADATAX               =

\*     MARC\_APS\_EXTDATA            =

\*     MARC\_APS\_EXTDATAX           =

&nbsp;  IMPORTING

&nbsp;    RETURN                      = LS\_RETURN

&nbsp;  TABLES

&nbsp;    MATERIALDESCRIPTION         = LT\_DESC

\*     UNITSOFMEASURE              =

\*     UNITSOFMEASUREX             =

\*     INTERNATIONALARTNOS         =

\*     MATERIALLONGTEXT            =

\*     TAXCLASSIFICATIONS          =

\*     RETURNMESSAGES              =

\*     PRTDATA                     =

\*     PRTDATAX                    =

\*     EXTENSIONIN                 =

\*     EXTENSIONINX                =

\*     UNITSOFMEASURECWM           =

\*     UNITSOFMEASURECWMX          =

\*     SEGMRPGENERALDATA           =

\*     SEGMRPGENERALDATAX          =

\*     SEGMRPQUANTITYDATA          =

\*     SEGMRPQUANTITYDATAX         =

\*     SEGVALUATIONTYPE            =

\*     SEGVALUATIONTYPEX           =

\*     SEGSALESSTATUS              =

\*     SEGSALESSTATUSX             =

\*     SEGWEIGHTVOLUME             =

\*     SEGWEIGHTVOLUMEX            =

\*     DEMAND\_PENALTYDATA          =

\*     DEMAND\_PENALTYDATAX         =

\*     NFMCHARGEWEIGHTS            =

\*     NFMCHARGEWEIGHTSX           =

\*     NFMSTRUCTURALWEIGHTS        =

\*     NFMSTRUCTURALWEIGHTSX       =

&nbsp;           .



&nbsp; APPEND LS\_RETURN TO LT\_RETURN.

&nbsp; LOOP AT LT\_RETURN INTO LS\_RETURN.



&nbsp;   WRITE:/ LS\_RETURN-MESSAGE.





ENDLOOP.



&nbsp; CLEAR :LS\_RETURN ,LS\_CLIENTDATA ,LS\_CLIENTDATAX ,LS\_HEADDATA.

&nbsp; REFRESH: LT\_DESC ,LT\_RETURN.



&nbsp; ENDLOOP.











