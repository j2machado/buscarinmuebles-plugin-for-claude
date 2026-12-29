---
name: buscar-propiedades
description: Search real estate listings in Venezuela (apartments, houses, commercial, land) for rent or sale. Use when the user asks to find, search, or browse properties in Venezuela, by city, neighborhood, price, bedrooms, bathrooms, or other filters - in English or Spanish.
---

To search properties with the Buscar Inmuebles connector:

1. Prefer `search_properties_natural_language` when the user describes what they want in a sentence - it works best in Spanish (e.g. "apartamentos en alquiler en Los Samanes de $1500 o menos"), but also accepts English.
2. Use `search_properties` with explicit filters (city, neighborhood, propertyType, transactionType, minPrice/maxPrice, bedrooms, bathrooms, parkingSpaces, etc.) when the user gives discrete criteria, or to refine a previous search.
3. Each result's `propertyId` is an opaque identifier, not an MLS code - use it, not any MLS number, when the user picks one listing.
4. Once the user chooses a specific listing, call `get_property` once with that `propertyId` to get the full description, amenities, photo/video gallery, and agent name. Don't call it in a loop over a result list.
5. Present price, location (neighborhood/city), bedrooms, bathrooms, area (m²), and a link back to the original listing. Buscar Inmuebles aggregates public listings from third-party sources (currently Rent-A-House/FlexMLS) rather than its own inventory, so always keep the listing's own link in the reply.
