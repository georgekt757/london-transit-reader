# london-transit-reader

This program is to retrieve London rail transit data by reading from TfL's API, and then return it in a
neat, user-friendly format. It will able to get the status of all London Underground, London
Overground, Docklands Light Railway, Trams, and Elizabeth line services.

This project was partially completed in a now-private repo, but because I didn't like how it was being
set-up and used, I have decided to rebuild the entire project largely from the ground-up, reusing what's
necessary and rewriting everything else.

## Usage

Coming soon!

You will not need any API keys from TfL for this. It is a gratis service that TfL provides, though
you're limited to 50 requests per minute.

Be advised that this program is still in an early stage of development, and it **presently does
*NOT* include any error handling!** Pass an argument that does not exist, and the program **will**
crash! Exception handling will come shortly!

## Licensing and attribution

The source code for this program is distributed under the terms of the GNU General Public License
v3 or later. You may read it by opening [./LICENSE](./LICENSE). Alternatively, you
may obtain a copy of it by [opening this link](https://www.gnu.org/licenses/gpl-3.0.en.html).

The data and API are provided by Transport for London (TfL) as part of its Transport Data Service.
You may read the terms and conditions of this service by
[opening this link](https://tfl.gov.uk/corporate/terms-and-conditions/transport-data-service)

Powered by TfL Open Data

'Contains OS data © Crown copyright and database rights 2016' and Geomni UK Map data © and
database rights [2019]

This is an independent open source project that is in no way affiliated with or endorsed by
Transport for London
