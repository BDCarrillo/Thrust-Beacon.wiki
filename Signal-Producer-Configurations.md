### Location:
Signal Producer Configurations are stored in the Storage folder of the world's save file. Look for "SignalProducerConfig.cfg"

***
### Overview:
Signal Producers can include anything that can produce power or thrust.  The current output is divided by the given divisor value to add to the overall signal output.  If a producer does not have an entry in this config file, the defaults specified in the Server Configuration will be used.

***
### Fields:

| Name | Type | Description |
| --- | --- | --- |
| Key | Text | Block subtypeID |
| Value | Integer | Amount to divide current output (power or thrust) by |


***
### Samples:
The sample below is written automatically when first loading the mod with example values for the Aryx-Lynxon Drive Systems mod.

```            
<?xml version="1.0" encoding="utf-16"?>
<SignalProducerCfgDict xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <cfg>
    <dictionary>
      <item>
        <Key>ARYLNX_RAIDER_Epstein_Drive</Key>
        <Value>733</Value>
      </item>
      <item>
        <Key>ARYLNX_QUADRA_Epstein_Drive</Key>
        <Value>625</Value>
      </item>
      <item>
        <Key>ARYLNX_MUNR_Epstein_Drive</Key>
        <Value>1385</Value>
      </item>
      <item>
        <Key>ARYLNX_Epstein_Drive</Key>
        <Value>1000</Value>
      </item>
      <item>
        <Key>ARYLNX_ROCI_Epstein_Drive</Key>
        <Value>1138</Value>
      </item>
      <item>
        <Key>ARYLYNX_SILVERSMITH_Epstein_DRIVE</Key>
        <Value>750</Value>
      </item>
      <item>
        <Key>ARYLNX_SCIRCOCCO_Epstein_Drive</Key>
        <Value>1447</Value>
      </item>
      <item>
        <Key>ARYLNX_Mega_Epstein_Drive</Key>
        <Value>1440</Value>
      </item>
      <item>
        <Key>ARYLNX_RZB_Epstein_Drive</Key>
        <Value>250</Value>
      </item>
      <item>
        <Key>ARYXLNX_YACHT_EPSTEIN_DRIVE</Key>
        <Value>1250</Value>
      </item>
      <item>
        <Key>ARYLNX_PNDR_Epstein_Drive</Key>
        <Value>1052</Value>
      </item>
      <item>
        <Key>ARYLNX_DRUMMER_Epstein_Drive</Key>
        <Value>1206</Value>
      </item>
      <item>
        <Key>ARYLNX_Leo_Epstein_Drive</Key>
        <Value>1233</Value>
      </item>
      <item>
        <Key>LynxRcsThruster1</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>AryxRCSRamp</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>AryxRCSHalfRamp</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>AryxRCSSlant</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>AryxRCS</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>ARYLNX_MESX_Epstein_Drive1</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>ARYLNX_MESX_Epstein_Drive2</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>Silverfish_RCS</Key>
        <Value>5184</Value>
      </item>
      <item>
        <Key>SmallBlockSmallGenerator</Key>
        <Value>12345</Value>
      </item>
    </dictionary>
  </cfg>
</SignalProducerCfgDict>
```

