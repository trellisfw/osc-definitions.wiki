# Trellis++ 

# Background

# Architecture

### Trellis++ model without TEEs

The creation of a group and member-private-keys follows the next steps:
* The issuer creates an issuing-private-key for the new group.
* The issuer creates the group certificate that contains the group-public-key.
* Through bulk-provisioning, the issuer generates unique Intel EPID member-private-keys.
* A member creates an Intel EPID signature digitally signing a message m with the Intel EPID member-private-key.
* The verifier checks the validity of a digital signature using the group-public-key that is embedded in the group digital certificate.

Some notes regarding the issuer and group signatures:

* The issuer keeps the issuing-private-key in a secure place.
* The issuer builds and maintains the revocation lists.
* The issuer forgets any member-private-keys.
* A single group-public-key corresponds to every member-private-key in the group.
* The generated Intel EPID signature does not reveal any member's private identifiable information.

**Note: Full description of use cases and applications will be posted after paper publication**.

# **4.0 Example Applications**
There are an enormous number of potential applications for Trellis++ with its OSC+PAC model.  Here we show a few illustrative examples, but this list should by no means be considered exhaustive or even fully representative.

## 4.1 Trust Level 1: Automated Sustainability Reporting
A Consumer-Facing Food Company, known as CFFC, wishes to create periodic sustainability reports for consumers to strengthen their brand.  

## 4.2 Trust Level 1: Planting Date Reporting
A farmer would like to report the dates they planted various fields to the Farm Services Agency (FSA).  

## 4.3 Trust Level 2: Net Nutrient Application from Animal Waste Fertilizer

A livestock farmer must maintain records of total nitrogen, phosphorous, and potassium amounts applied to farm fields through the spreading of manure for approval from state environmental agencies.  
	
## 4.4 Trust Level 2: Certified Fishing Catch Area
The global fishing industry would like to eliminate over-fishing by requiring fishing vessels to catch fish only in approved areas. 

## 4.5 Trust Level 2: Export Certification for Product Applications
In fresh produce, often each export market has their own rules and regulations around which crop protection products (herbicides, insecticides, fungicides, etc.) can be applied to particular crops.  

## 4.6 Trust Level 3: Organic Mass Balance
One of the more difficult certification problems is characterized by a mass balance.  In its simplest form, there is some mass of product that has been certified to be produced (either based upon the total inputs to the process, or based upon a human auditor’s assessment), and the industry would like to know that the seller of a product indeed can certifiably produce that amount of that product.  For example, if an organic farmer could receive a certification that they can or did produce 10 tons of organic apples, downstream buyers of those apples would like to know that the farmer has not re-used that 10-ton organic certification multiple times with multiple buyers, thereby selling potentially non-organic apples under an organic certificate.


