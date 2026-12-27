## Overview

WireGuard Manager is a hosted web panel for keeping several WireGuard servers and their peers in one place. It assigns peer IP addresses automatically, generates key pairs on the server and stores them encrypted at rest, and exports each server and peer as a .conf file or a QR code for the mobile apps.

## Setup

Create an account, add a server with its endpoint and address range, then add peers. Download the server config to your own WireGuard host (VPS, router or homelab box) and scan the peer QR codes on phones. The panel only manages configuration files: the WireGuard tunnel itself runs on your machines. The panel is hosted and cannot be self-hosted.

## Pricing

The free plan covers 1 server and 3 peers. [Pro](https://wg.vpnsmith.com/pricing) removes the limits for 9 EUR per month, with a 7-day trial.
