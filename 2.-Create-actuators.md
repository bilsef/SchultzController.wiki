Create one actuator for each of the following functions.  If you are using multiple controllers, you will need one set of actuators for each controller.

* GetID
* Pre-Pick (open shutter)
* Post-Pick (advance tape)
* AdvanceIgnoreError
* GetCount
* ClearCount
* GetPitch
* TogglePitch
* GetStatus

### Paste this into your machine.xml file actuators section
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzPrePick" name="SchultzPrePick" index="0">`
>             `<head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>`
>             `<safe-z value="0.0" units="Millimeters"/>`
>          `</actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzPostPick" name="SchultzPostPick" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetCount" name="SchultzGetCount" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzClearCount" name="SchultzClearCount" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetPitch" name="SchultzGetPitch" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetStatus" name="SchultzGetStatus" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzGetID" name="SchultzGetID" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="actSchultzAdvBypErr" name="SchultzAdvBypErr" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>
>          <actuator class="org.openpnp.machine.reference.ReferenceActuator" id="SchultzTogglePitch" name="SchultzTogglePitch" index="0">
>             <head-offsets units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>             <safe-z value="0.0" units="Millimeters"/>
>          </actuator>

### Next, add the gcode for each actuator to the gcode-driver

>              <gcode-driver communications="serial" connection-keep-alive="false" units="Millimeters" max-feed-rate="1000" backlash-offset-x="-1.0" backlash-offset-y="-1.0" non-squareness-factor="0.0" backlash-feed-rate-factor="0.1" timeout-milliseconds="2000" connect-wait-time-milliseconds="3000" visual-homing-enabled="false" backslash-escaped-characters-enabled="false" name="Schultz Controller">
>                <serial line-ending-type="LF" port-name="COM5" baud="115200" flow-control="Off" data-bits="Eight" stop-bits="One" parity="None" set-dtr="false" set-rts="false" name="SerialPortCommunications"/>
>                <tcp line-ending-type="LF" ip-address="127.0.0.1" port="23" name="TcpCommunications"/>
>                <homing-fiducial-location units="Millimeters" x="0.0" y="0.0" z="0.0" rotation="0.0"/>
>                <command type="COMMAND_CONFIRM_REGEX">
>                   <text><![CDATA[^ok.*]]></text>
>                </command>
>                <command type="COMMAND_ERROR_REGEX">
>                   <text><![CDATA[^error.*]]></text>
>                </command>
>                <command head-mountable-id="actSchultzPrePick" type="ACTUATE_DOUBLE_COMMAND">
>                   <text><![CDATA[M600N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzPostPick" type="ACTUATE_DOUBLE_COMMAND">
>                   <text><![CDATA[M601N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzClearCount" type="ACTUATE_DOUBLE_COMMAND">
>                   <text><![CDATA[M623N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetCount" type="ACTUATOR_READ_REGEX">
>                   <text><![CDATA[^ok.*count: (?<Value>\d+).*]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetPitch" type="ACTUATOR_READ_REGEX">
>                   <text><![CDATA[^ok.(?<Value>.+)]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetStatus" type="ACTUATOR_READ_REGEX">
>                   <text><![CDATA[^ok.*Status: (?<Value>.+)]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetID" type="ACTUATOR_READ_REGEX">
>                   <text><![CDATA[^ok.*ID: (?<Value>.+)]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetCount" type="ACTUATOR_READ_WITH_DOUBLE_COMMAND">
>                   <text><![CDATA[M603N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetPitch" type="ACTUATOR_READ_WITH_DOUBLE_COMMAND">
>                   <text><![CDATA[M608N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetStatus" type="ACTUATOR_READ_WITH_DOUBLE_COMMAND">
>                   <text><![CDATA[M602N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzGetID" type="ACTUATOR_READ_WITH_DOUBLE_COMMAND">
>                   <text><![CDATA[M610N{IntegerValue}]]></text>
>                </command>
>                <command head-mountable-id="actSchultzAdvBypErr" type="ACTUATE_DOUBLE_COMMAND">
>                   <text><![CDATA[M601N{IntegerValue}X1]]></text>
>                </command>
>                <command head-mountable-id="SchultzTogglePitch" type="ACTUATE_DOUBLE_COMMAND">
>                   <text><![CDATA[M628N{IntegerValue}]]></text>
>                </command>
>                <sub-drivers class="java.util.ArrayList"/>
>                <axes class="java.util.ArrayList"/>
>             </gcode-driver>
