# 13 — New Laptop Missing Engineering Shared Drive

## Ticket Information

**Ticket:** INC175344  
**Priority:** Medium  
**User:** Chris Nguyen  
**Department:** Engineering  
**Issue:** Department shared drive missing after receiving a new laptop.

## Problem

The user received a new laptop and could not locate the Engineering department shared drive. Other functionality on the laptop was working normally, and the shared drive had previously been available on the user's old device.

The issue prevented the user from accessing team files required for collaborative work.

## Troubleshooting

- Confirmed that the new laptop was otherwise functioning normally.
- Confirmed that the Engineering shared drive had been available on the previous laptop.
- Determined that the network drive needed to be mapped on the new device.
- Consulted internal File Server documentation to identify the correct Engineering UNC path and standard department drive letter.
- Connected to the user's PC through Remote Support.
- Opened File Explorer and selected **Map network drive**.
- Mapped the Engineering department share using the documented UNC path.
- Verified that the mapped drive appeared successfully in **This PC**.

## Root Cause

The Engineering department network drive had not been mapped on the user's newly issued laptop.

## Resolution

Mapped the Engineering department shared drive using the correct UNC path and drive configuration from internal documentation.

The mapping completed successfully and the department drive became available on the new laptop.

## Skills Demonstrated

- Network drive mapping
- UNC path configuration
- Windows File Explorer
- File server documentation
- Remote user support
- Troubleshooting new-device configuration
- Service desk communication
- Incident documentation

## Outcome

The Engineering shared drive was successfully restored on the user's new laptop, allowing access to department files and collaborative resources.
