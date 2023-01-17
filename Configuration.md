Welcome to the OpenDTU_Wireguard wiki!

To use this fork, add in the include directory the file "defaults_wiregard.h" with the following content

// SPDX-License-Identifier: GPL-2.0-or-later
#pragma once

#define WG_ENABLED <true/false>
#define WG_LOCAL_IP "<IP_ADDRESS>"
#define WG_OPENDTU_PUBLIC_KEY "<PUBLIC_KEY>"
#define WG_OPENDTU_PRIVATE_KEY "<PRIVATE_KEY>="
#define WG_ENDPOINT_PUBLIC_KEY "<PUBLIC_KEY>"
#define WG_ENDPOINT_ADDRESS "<IP_ADDRESS>"
#define WG_ENDPOINT_PORT <PORT>