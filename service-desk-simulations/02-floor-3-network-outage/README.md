# Floor 3 Network Outage – Service Desk Simulation

## Ticket Overview
- **Ticket ID:** INC0012858
- **Priority:** Critical
- **Reported by:** Mike Reeves
- **Department:** Facilities
- **Location:** Floor 3
- **Issue:** Complete loss of internet connectivity
- **Business Impact:** Multiple departments unable to work
- **Status:** Resolved

- ## Scenario

A critical incident was reported after users across the 3rd floor suddenly lost internet connectivity. The outage affected multiple users and conference rooms, preventing access to websites and disrupting normal business operations.

Users on the 2nd floor confirmed that their internet connection was still working, indicating that the problem was isolated to the 3rd floor rather than affecting the entire organisation.

## Troubleshooting Performed

1. Reviewed the scope and business impact of the incident.
2. Confirmed that users on another floor still had internet connectivity.
3. Accessed the Server Room infrastructure monitoring tools.
4. Checked the status of the ISP, core router, firewall, switches, and wireless access points.
5. Confirmed that the ISP, core router, Floor 1 switch, Floor 2 switch, firewall, and Wi-Fi access points were online.
6. Identified the **Floor 3 Switch (`10.0.3.1`)** as being in an **ERROR** state.
7. Isolated the Floor 3 switch as the likely source of the outage.
   


 ## Resolution

The affected Floor 3 network switch was rebooted.

After the reboot, the switch returned to an **ONLINE** state and network connectivity was restored.

## Verification

The reporter was contacted after the switch recovered and asked to verify connectivity.

Mike confirmed that internet access was working again on the 3rd floor. The incident was therefore considered successfully resolved.

## Root Cause

The Floor 3 network switch had entered an error state, disrupting connectivity for devices relying on that switch.

## Skills Demonstrated

- Network troubleshooting
- Incident prioritisation
- Fault isolation
- Network infrastructure monitoring
- Network switch troubleshooting
- Business impact assessment
- Service restoration
- End-user communication
- Post-resolution verification
- Technical documentation


## Key Takeaway

This incident demonstrated the importance of determining the **scope of a network outage** before troubleshooting individual endpoints.

Because multiple users on Floor 3 were affected while Floor 2 remained operational, the troubleshooting process focused on shared network infrastructure serving the affected floor.

Infrastructure monitoring then identified the Floor 3 switch as the failed component.
