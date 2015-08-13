This page contains an overview of how the interface between EPICs and Acquaman is conducted. EPICs is a detailed and complex system, and so this page does not attempt to provide a comprehensive introduction to its usage and structure. 

There are several aspects to interfacing with EPICs, so not all of the following information may be relevant to a given task (for instance connecting to PVs which already exist will not require the setup of a softIoc).

## 1. Creating a SoftIoc
SoftIocs host EPICs PVs in a distributed fashion. Each PV can contain a set of subfields, which themselves can either be pure data, or PVs themselves. Each PV simply stores some state of a control, and a softIoc may host a database file which contains a number of PVs (more often than not related to each other in some way). In order to create a softIoc file for a set of PVs then, we are simply going to create a database file, and then invoke the EPICs softIoc command with the created database. 

### 1.1 Creating the Database File
Create a file using your favourite text editor with the name `BL<number>-ID-<identifier>-<title>.db` where `<number>` is the beamline identifying number, `<identifier>` is a unique identifier for that beamline, and `<title>` is some title that describes the common link between the PVs to contained. For example the SGM hexapod PV db file is named `BL1611-ID-1-HexapodAddon.db`.

#### 1.1.1 Standard PV types
Within this file a number of PVs will need to be created. There is often a semi standard format for common types of PV, which means if they follow this structure interfacing with them in Acquaman is much easier. These include:
- **A simple read PV** ~ Just contains a feedback PV
- **A read/write PV** ~ Contains a setpoint PV which is written to, and a feedback PV which is read from
- **PV with status** ~ Contains a setpoint PV which is written to, a feedback PV which is read from, and a status PV which enumerates through standard values representing states (see below).

#### 1.1.2 Standard PV Names
Each of these PVs is given a unique name, which also follows a standard format:

| Type | Style | Example | EPICs field type |
|------|-------|---------|------------------|
| setpoint | `<device_type><beamline_number>-<room_number>-I10-<device_identifier>:<component>:<units>` | HXPD1611-4-I10-01:X:mm | ao |
| feedback | `<device_type><beamline_number>-<room_number>-I10-<device_identifier>:<component>:<units>:fbk` | HXPD1611-4-I10-01:X:mm:fbk | ao |
| status | `<device_type><beamline_number>-<room_number>-I10-<device_identifier>:<component>:status` | HXPD1611-4-I10-01:X | mbbi |

#### 1.1.3 EPICS field types
Each of these types are created using one of two of EPICs' standard field types:
- **ao** ~ Analog output. Used for storing out double values.
- **mbbi** ~ Multi bit binary input. Used for representing an enumeration.

**NOTE:** There are many more EPICs field types, and information for them can be found [here](http://www.aps.anl.gov/epics/EpicsDocumentation/AppDevManuals/RecordRef/Recordref-3.html)

##### 1.1.3.1 Analog Output Field
The analog output field stores a double precision floating point value, which can be read from and written to. It contains a number of sub-field types:

| Type | Description | Example |
|------|-------------|---------|
| VAL | Value field. Stores the actual double value. Takes the default value to which the field will be initialized on starting the softIoc. |  `field( VAL, "0" )` - A VAL field which will be initialized to 0 |
| DRVH | Drive high. A ceiling value for the VAL field. Writing a higher value than this to the VAL field will cause it to take on the value of DRVH | `field( DRVH, "17.0001")` - A DRVH field which will be initialized to 17.0001. |
| DRVL | Drive low. A floor value for the VAL field. Writing a lower value than this to the VAL field will cause it to take on the value of DRVL | `field( DRVL, "-17.0001")` - A DRVL field which will be initialized to -17.0001. |
| EGU | Engineering units. Denotes the units in which the VAL field is measured | `field( EGU "mm" )` - An EGU field which will be initialized to mm. |

Analog output records for the setpoint and feedback can therefore be created with the following format:
```
record( ao, "HXPD1611-4-I10-01:Z:mm" )
{
        field( VAL, "0" )
        field( DRVH, "6.5001" )
        field( DRVL, "-6.5001" )
        field( EGU, "mm" )
        field( MDEL, "-1" )
}
```
* A setpoint record for a PV with the name `HXPD1611-4-I10-01:X:mm` which will be initialized with a VAL of 0, a DRVH of 6.5001, a DRVL of -6.5001, EGUs of mm and ....*
