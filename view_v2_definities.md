# VIEW vb_subject
samenvoeging alle soorten subjecten: natuurlijk en niet-natuurlijk.

beschikbare kolommen:
* objectid: uniek id bruikbaar voor arcgis,
* subject_identif: natuurlijke id van subject      
* soort: soort subject zoals natuurlijk, niet-natuurlijk enz.  
* geslachtsnaam: geen beschrijving!       
* voorvoegsel: geen beschrijving!     
* voornamen: geen beschrijving!     
* aand_naamgebruik:
        - E (= Eigen geslachtsnaam)
        - N (=Geslachtsnaam echtgenoot/geregistreerd partner na eigen geslachtsnaam)
        - P (= Geslachtsnaam echtgenoot/geregistreerd partner)
        - V (= Geslachtsnaam evhtgenoot/geregistreerd partner voor eigen geslachtsnaam)        
* geslachtsaand: M/V   
* naam: samengestelde naam bruikbaar voor natuurlijke en niet-natuurlijke subjecten
* woonadres: meegeleverd adres buiten BAG koppeling om      
* geboortedatum: geen beschrijving!       
* geboorteplaats: geen beschrijving!       
* overlijdensdatum: geen beschrijving!       
* bsn: geen beschrijving!       
* organisatie_naam: naam niet natuurlijk subject      
* rechtsvorm: geen beschrijving!  
* statutaire_zetel: geen beschrijving!      
* rsin: geen beschrijving!        
* kvk_nummer: geen beschrijving!

```
CREATE OR REPLACE VIEW
    vb_subject
    (
        objectid,
        subject_identif,
        soort,
        geslachtsnaam,
        voorvoegsel,
        voornamen,
        aand_naamgebruik,
        geslachtsaand,
        naam,
        woonadres,
        geboortedatum,
        geboorteplaats,
        overlijdensdatum,
        bsn,
        organisatie_naam,
        rechtsvorm,
        statutaire_zetel,
        rsin,
        kvk_nummer
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    s.identif as subject_identif,
    s.clazz                         AS soort,
    np.nm_geslachtsnaam             AS geslachtsnaam,
    np.nm_voorvoegsel_geslachtsnaam AS voorvoegsel,
    np.nm_voornamen                 AS voornamen,
    np.aand_naamgebruik,
    CASE
        WHEN ((np.geslachtsaand)::text = '1'::text)
        THEN 'M'::CHARACTER VARYING(1)
        WHEN ((np.geslachtsaand)::text = '2'::text)
        THEN 'V'::CHARACTER VARYING(1)
        WHEN ((np.geslachtsaand)::text = '3'::text)
        THEN 'X'::CHARACTER VARYING(1)
        ELSE np.geslachtsaand
    END AS geslachtsaand,
    CASE
        WHEN (nnp.naam IS NOT NULL)
        THEN (nnp.naam)::CHARACTER VARYING(1000)
        ELSE ((((((COALESCE(np.nm_voornamen, ''::CHARACTER VARYING))::text || ' '::text) ||
            (COALESCE(np.nm_voorvoegsel_geslachtsnaam, ''::CHARACTER VARYING))::text) || ' '::text)
            || (COALESCE(np.nm_geslachtsnaam, ''::CHARACTER VARYING))::text))::CHARACTER VARYING
            (1000)
    END                     AS naam,
    inp.va_loc_beschrijving AS woonadres,
    CASE
        WHEN ((s.clazz)::text = 'INGESCHREVEN NATUURLIJK PERSOON'::text)
            AND LENGTH(inp.gb_geboortedatum::text)=8
        THEN (
                SUBSTRING(TO_CHAR(inp.gb_geboortedatum,'99999999'),2,4) || '-' || 
                SUBSTRING(TO_CHAR(inp.gb_geboortedatum,'99999999'),6,2) || '-' || 
                SUBSTRING(TO_CHAR(inp.gb_geboortedatum,'99999999'),8,2) 
              )::VARCHAR(10)
        WHEN ((s.clazz)::text = 'ANDER NATUURLIJK PERSOON'::text)
            AND LENGTH(anp.geboortedatum::text)=8
        THEN (
                SUBSTRING(TO_CHAR(anp.geboortedatum, '99999999'),2,4) || '-' || 
                SUBSTRING(TO_CHAR(anp.geboortedatum, '99999999'),6,2) || '-' || 
                SUBSTRING(TO_CHAR(anp.geboortedatum, '99999999'),8,2)  
              )::VARCHAR(10)
        WHEN ((s.clazz)::text = 'INGESCHREVEN NATUURLIJK PERSOON'::text)
           AND LENGTH(inp.gb_geboortedatum::text)=5
        THEN '0001-01-01'::VARCHAR(10)
        WHEN ((s.clazz)::text = 'ANDER NATUURLIJK PERSOON'::text)
            AND LENGTH(anp.geboortedatum::text)=5
        THEN '0001-01-01'::VARCHAR(10)
        ELSE NULL::VARCHAR(10)
    END                   AS geboortedatum,
    inp.gb_geboorteplaats AS geboorteplaats,
    CASE
        WHEN ((s.clazz)::text = 'INGESCHREVEN NATUURLIJK PERSOON'::text)
            AND LENGTH(inp.ol_overlijdensdatum::text)=8
        THEN (
                SUBSTRING(TO_CHAR(inp.ol_overlijdensdatum,'99999999'),2,4) || '-' || 
                SUBSTRING(TO_CHAR(inp.ol_overlijdensdatum,'99999999'),6,2) || '-' || 
                SUBSTRING(TO_CHAR(inp.ol_overlijdensdatum,'99999999'),8,2) 
              )::VARCHAR(10)
        WHEN ((s.clazz)::text = 'ANDER NATUURLIJK PERSOON'::text)
            AND LENGTH(anp.overlijdensdatum::text)=8
        THEN (
                SUBSTRING(TO_CHAR(anp.overlijdensdatum, '99999999'),2,4) || '-' || 
                SUBSTRING(TO_CHAR(anp.overlijdensdatum, '99999999'),6,2) || '-' || 
                SUBSTRING(TO_CHAR(anp.overlijdensdatum, '99999999'),8,2)  
              )::VARCHAR(10)
        WHEN ((s.clazz)::text = 'INGESCHREVEN NATUURLIJK PERSOON'::text)
           AND LENGTH(inp.ol_overlijdensdatum::text)=5
        THEN '0001-01-01'::VARCHAR(10)
        WHEN ((s.clazz)::text = 'ANDER NATUURLIJK PERSOON'::text)
            AND LENGTH(anp.overlijdensdatum::text)=5
        THEN '0001-01-01'::VARCHAR(10)
        ELSE NULL::VARCHAR(10)
    END                   AS overlijdensdatum,
    inp.bsn::INTEGER,
    nnp.naam AS organisatie_naam,
    innp.rechtsvorm,
    innp.statutaire_zetel,
    innp.rsin::INTEGER,
    s.kvk_nummer::INTEGER
FROM
    (((((subject s
LEFT JOIN
    nat_prs np
ON
    (((
                s.identif)::text = (np.sc_identif)::text)))
LEFT JOIN
    ingeschr_nat_prs inp
ON
    (((
                inp.sc_identif)::text = (np.sc_identif)::text)))
LEFT JOIN
    ander_nat_prs anp
ON
    (((
                anp.sc_identif)::text = (np.sc_identif)::text)))
LEFT JOIN
    niet_nat_prs nnp
ON
    (((
                nnp.sc_identif)::text = (s.identif)::text)))
LEFT JOIN
    ingeschr_niet_nat_prs innp
ON
    (((
                innp.sc_identif)::text = (nnp.sc_identif)::text)));
```
# VIEW vb_adres
volledig adres zonder locatie

beschikbare kolommen:
* objectid: uniek id bruikbaar voor arcgis,
* na_identif: natuurlijke id van adres      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* gemeente: geen beschrijving!,
* woonplaats: geen beschrijving!,
* straatnaam: geen beschrijving!,
* huisnummer: geen beschrijving!,
* huisletter: geen beschrijving!,
* huisnummer_toev: geen beschrijving!,
* postcode: geen beschrijving!,
* geor_identif: natuurlijk id van gemeentelijke openbare ruimte,
* wpl_identif: natuurlijk id van woonplaats,
* gem_code: gemeentecode


```
CREATE OR REPLACE VIEW
    vb_adres
    (
        objectid,
        na_identif,
        na_status,
        begin_geldigheid,
        begin_geldigheid_datum,
        gemeente,
        woonplaats,
        straatnaam,
        huisnummer,
        huisletter,
        huisnummer_toev,
        postcode,
        geor_identif,
        wpl_identif,
        gem_code
    ) AS
SELECT
    (row_number() OVER ())::INTEGER                            AS objectid,
    na.sc_identif                                              AS na_identif,
    na.status                                             		 AS na_status,
    (CASE
        WHEN position('-' IN addrobj.dat_beg_geldh) = 5
        THEN addrobj.dat_beg_geldh
        ELSE 
            substring(addrobj.dat_beg_geldh,1,4) || '-' ||
          	substring(addrobj.dat_beg_geldh,5,2) || '-' || 
          	substring(addrobj.dat_beg_geldh,7,2)       
    END)::CHARACTER VARYING(10) AS begin_geldigheid,
    CASE
        WHEN position('-' IN addrobj.dat_beg_geldh) = 5
        THEN to_date(addrobj.dat_beg_geldh, 'YYYY-MM-DD'::text)
        ELSE to_date(addrobj.dat_beg_geldh, 'YYYYMMDDHH24MISSUS'::text)
    END AS begin_geldigheid_datum,
    gem.naam                                                   AS gemeente,
    CASE
        WHEN (addrobj.fk_6wpl_identif IS NOT NULL)
        THEN
            (
                SELECT
                    wnplts.naam
                FROM
                    wnplts
                WHERE
                    ((wnplts.identif)::text = (addrobj.fk_6wpl_identif)::text))
        ELSE wp.naam
    END                  AS woonplaats,
    geor.naam_openb_rmte AS straatnaam,
    addrobj.huinummer::INTEGER    AS huisnummer,
    addrobj.huisletter,
    addrobj.huinummertoevoeging AS huisnummer_toev,
    addrobj.postcode,
    geor.identifcode as geor_identif,
    wp.identif as wpl_identif,
    gem.code::INTEGER  as gem_code
FROM
    (((((nummeraand na
LEFT JOIN
    addresseerb_obj_aand addrobj
ON
    (((
                addrobj.identif)::text = (na.sc_identif)::text)))
JOIN
    gem_openb_rmte geor
ON
    (((
                geor.identifcode)::text = (addrobj.fk_7opr_identifcode)::text)))
LEFT JOIN
    openb_rmte_wnplts orwp
ON
    (((
                geor.identifcode)::text = (orwp.fk_nn_lh_opr_identifcode)::text)))
LEFT JOIN
    wnplts wp
ON
    (((
                orwp.fk_nn_rh_wpl_identif)::text = (wp.identif)::text)))
LEFT JOIN
    gemeente gem
ON
    ((
            wp.fk_7gem_code = gem.code)));           
```

# VIEW vb_pand
pand met datum veld voor begin geldigheid en objectid voor arcgis

beschikbare kolommen:
* objectid: uniek id bruikbaar voor arcgis,
* identif: natuurlijke id van pand      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* bouwjaar: geen beschrijving!,
* status: geen beschrijving!,
* the_geom: pandvlak

```                
CREATE OR REPLACE VIEW
    vb_pand
    (
        objectid,
        pand_identif,
        begin_geldigheid,
        begin_geldigheid_datum,
        bouwjaar,
        status,
        the_geom
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    pand.identif as pand_identif,
    (CASE
        WHEN position('-' IN pand.dat_beg_geldh) = 5
        THEN pand.dat_beg_geldh
        ELSE 
            substring(pand.dat_beg_geldh,1,4) || '-' ||
          	substring(pand.dat_beg_geldh,5,2) || '-' || 
          	substring(pand.dat_beg_geldh,7,2)       
    END)::CHARACTER VARYING(10) AS begin_geldigheid,
    CASE
        WHEN position('-' IN pand.dat_beg_geldh) = 5
				THEN to_date(pand.dat_beg_geldh, 'YYYY-MM-DD'::text)
				ELSE to_date(pand.dat_beg_geldh, 'YYYYMMDDHH24MISSUS'::text)
		END AS begin_geldigheid_datum,
	    pand.oorspronkelijk_bouwjaar::INTEGER                            AS bouwjaar,
    pand.status,
    pand.geom_bovenaanzicht AS the_geom
FROM
    pand;
```
# VIEW vb_benoemd_obj_adres
alle benoemde objecten (vbo, standplaats en ligplaats) met adres, puntlocatie, objectid voor arcgis en bij vbo referentie naar pand

beschikbare kolommen:
* benoemdobj_identif: natuurlijke id van benoemd object      
* na_identif: natuurlijke id van nummeraanduiding      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* pand_identif: natuurlijk id van pand dat aan dit object gekoppeld is (alleen vbo),
* gemeente: geen beschrijving!,
* woonplaats: geen beschrijving!,
* straatnaam: geen beschrijving!,
* huisnummer: geen beschrijving!,
* huisletter: geen beschrijving!,
* huisnummer_toev: geen beschrijving!,
* postcode: geen beschrijving!,
* status: geen beschrijving!,
* the_geom: puntlocatie

```    
CREATE OR REPLACE VIEW
    vb_benoemd_obj_adres
    (
        objectid,
        benoemdobj_identif,
        na_identif,
        na_status,
        begin_geldigheid,
        begin_geldigheid_datum,
        pand_identif,
        soort,
        gemeente,
        woonplaats,
        straatnaam,
        huisnummer,
        huisletter,
        huisnummer_toev,
        postcode,
        status,
        gebruiksdoelen,
        oppervlakte_obj,
        the_geom
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    qry.benoemdobj_identif,
    qry.na_identif,
    qry.na_status,
    qry.begin_geldigheid,
    qry.begin_geldigheid_datum,
    qry.pand_identif,
    qry.soort,
    qry.gemeente,
    qry.woonplaats,
    qry.straatnaam,
    qry.huisnummer::INTEGER,
    qry.huisletter,
    qry.huisnummer_toev,
    qry.postcode,
    qry.status,
    qry.gebruiksdoelen,
    qry.oppervlakte_obj::INTEGER,
    qry.the_geom::geometry(POINT,28992)
FROM
    (
        SELECT
            vvla.vbo_identif as benoemdobj_identif,
            vvla.na_identif,
            vvla.na_status,
            vvla.begin_geldigheid,
        		vvla.begin_geldigheid_datum,
            vvla.pand_identif,
            'VBO'::CHARACTER VARYING(50) AS soort,
            vvla.gemeente,
            vvla.woonplaats,
            vvla.straatnaam,
            vvla.huisnummer,
            vvla.huisletter,
            vvla.huisnummer_toev,
            vvla.postcode,
            vvla.status,
            vvla.gebruiksdoelen,
            vvla.oppervlakte_obj,
            vvla.the_geom
        FROM
            vb_vbo_adres vvla
        UNION ALL
        SELECT
            vlla.lpl_identif as benoemdobj_identif,
            vlla.na_identif,
            vlla.na_status,
            vlla.begin_geldigheid,
        		vlla.begin_geldigheid_datum,
            NULL::CHARACTER VARYING(16)        AS pand_identif,
            'LIGPLAATS'::CHARACTER VARYING(50) AS soort,
            vlla.gemeente,
            vlla.woonplaats,
            vlla.straatnaam,
            vlla.huisnummer,
            vlla.huisletter,
            vlla.huisnummer_toev,
            vlla.postcode,
            vlla.status,
            NULL::CHARACTER VARYING(500)        AS gebruiksdoelen,
            NULL::INTEGER        					AS oppervlakte_obj,
            vlla.the_geom
        FROM
            vb_ligplaats_adres vlla
        UNION ALL
        SELECT
            vsla.spl_identif as benoemdobj_identif,
            vsla.na_identif,
            vsla.na_status,
            vsla.begin_geldigheid,
        		vsla.begin_geldigheid_datum,
            NULL::CHARACTER VARYING(16)          AS pand_identif,
            'STANDPLAATS'::CHARACTER VARYING(50) AS soort,
            vsla.gemeente,
            vsla.woonplaats,
            vsla.straatnaam,
            vsla.huisnummer,
            vsla.huisletter,
            vsla.huisnummer_toev,
            vsla.postcode,
            vsla.status,
            NULL::CHARACTER VARYING(500)        AS gebruiksdoelen,
            NULL::INTEGER        					AS oppervlakte_obj,
            vsla.the_geom
        FROM
            vb_standplaats_adres vsla
    ) qry;
```
# VIEW vb_ben_obj_nevenadres
alle nevenadressen van een benoemde object (vbo, standplaats en ligplaats)
beschikbare kolommen:
* benoemdobj_identif: natuurlijke id van benoemd object      
* na_identif: natuurlijke id van nummeraanduiding      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* soort: vbo, ligplaats of standplaats
* gemeente: nevenadres,
* woonplaats: nevenadres,
* straatnaam: nevenadres,
* huisnummer: nevenadres,
* huisletter: nevenadres,
* huisnummer_toev: nevenadres,
* postcode: nevenadres

```    
create or replace view
    vb_ben_obj_nevenadres
    (
        benoemdobj_identif,
        na_identif,
        na_status,
        begin_geldigheid,
        begin_geldigheid_datum,
        soort,
        gemeente,
        woonplaats,
        straatnaam,
        huisnummer,
        huisletter,
        huisnummer_toev,
        postcode
    ) as
select
    qry.benoemdobj_identif,
    qry.na_identif,
    qry.na_status,
    qry.begin_geldigheid,
    qry.begin_geldigheid_datum,
    qry.soort,
    qry.gemeente,
    qry.woonplaats,
    qry.straatnaam,
    qry.huisnummer::INTEGER,
    qry.huisletter,
    qry.huisnummer_toev,
    qry.postcode
from
    (
						select
						    vna.fk_nn_lh_vbo_sc_identif as benoemdobj_identif,
						    vba.na_identif,
						    vba.na_status,
						    (CASE
						        WHEN position('-' IN vna.fk_nn_lh_vbo_sc_dat_beg_geldh) = 5
						        THEN vna.fk_nn_lh_vbo_sc_dat_beg_geldh
						        ELSE 
						            substring(vna.fk_nn_lh_vbo_sc_dat_beg_geldh,1,4) || '-' ||
						          	substring(vna.fk_nn_lh_vbo_sc_dat_beg_geldh,5,2) || '-' || 
						          	substring(vna.fk_nn_lh_vbo_sc_dat_beg_geldh,7,2)       
						    END)::CHARACTER VARYING(10) AS begin_geldigheid,
						    CASE
						        WHEN position('-' IN vna.fk_nn_lh_vbo_sc_dat_beg_geldh) = 5
        						THEN to_date(vna.fk_nn_lh_vbo_sc_dat_beg_geldh, 'YYYY-MM-DD'::text)
        						ELSE to_date(vna.fk_nn_lh_vbo_sc_dat_beg_geldh, 'YYYYMMDDHH24MISSUS'::text)
    						END AS begin_geldigheid_datum,
						    'VBO'::CHARACTER VARYING(50) AS soort,
						    vba.gemeente,
						    vba.woonplaats,
						    vba.straatnaam,
						    vba.huisnummer,
						    vba.huisletter,
						    vba.huisnummer_toev,
						    vba.postcode
						from
						    vb_adres vba
						join
						    verblijfsobj_nummeraand vna
						on
						    (vna.fk_nn_rh_nra_sc_identif = vba.na_identif)
						join
						    verblijfsobj vbo
						on
						    (vna.fk_nn_lh_vbo_sc_identif = vbo.sc_identif)
						where 
                vbo.fk_11nra_sc_identif <> vna.fk_nn_rh_nra_sc_identif
            union all
						select
						    lpa.fk_nn_lh_lpl_sc_identif as benoemdobj_identif,
						    vba.na_identif,
						    vba.na_status,
						    (CASE
						        WHEN position('-' IN lpa.fk_nn_lh_lpl_sc_dat_beg_geldh) = 5
						        THEN lpa.fk_nn_lh_lpl_sc_dat_beg_geldh
						        ELSE 
						            substring(lpa.fk_nn_lh_lpl_sc_dat_beg_geldh,1,4) || '-' ||
						          	substring(lpa.fk_nn_lh_lpl_sc_dat_beg_geldh,5,2) || '-' || 
						          	substring(lpa.fk_nn_lh_lpl_sc_dat_beg_geldh,7,2)       
						    END)::CHARACTER VARYING(10) AS begin_geldigheid,
						    CASE
						        WHEN position('-' IN lpa.fk_nn_lh_lpl_sc_dat_beg_geldh) = 5
        						THEN to_date(lpa.fk_nn_lh_lpl_sc_dat_beg_geldh, 'YYYY-MM-DD'::text)
        						ELSE to_date(lpa.fk_nn_lh_lpl_sc_dat_beg_geldh, 'YYYYMMDDHH24MISSUS'::text)
    						END AS begin_geldigheid_datum,
						    'ligplaats'::CHARACTER VARYING(50) AS soort,
						    vba.gemeente,
						    vba.woonplaats,
						    vba.straatnaam,
						    vba.huisnummer,
						    vba.huisletter,
						    vba.huisnummer_toev,
						    vba.postcode
						from
						    vb_adres vba
						join
						    ligplaats_nummeraand lpa
						on
						    (lpa.fk_nn_rh_nra_sc_identif = vba.na_identif)
						join
						    ligplaats lpl
						on
						    (lpa.fk_nn_lh_lpl_sc_identif = lpl.sc_identif)
						where 
                lpl.fk_4nra_sc_identif <> lpa.fk_nn_rh_nra_sc_identif
        union all
						select
						    spa.fk_nn_lh_spl_sc_identif as benoemdobj_identif,
						    vba.na_identif,
						    vba.na_status,
						    (CASE
						        WHEN position('-' IN spa.fk_nn_lh_spl_sc_dat_beg_geldh) = 5
						        THEN spa.fk_nn_lh_spl_sc_dat_beg_geldh
						        ELSE 
						            substring(spa.fk_nn_lh_spl_sc_dat_beg_geldh,1,4) || '-' ||
						          	substring(spa.fk_nn_lh_spl_sc_dat_beg_geldh,5,2) || '-' || 
						          	substring(spa.fk_nn_lh_spl_sc_dat_beg_geldh,7,2)       
						    END)::CHARACTER VARYING(10) AS begin_geldigheid,
						    CASE
						        WHEN position('-' IN spa.fk_nn_lh_spl_sc_dat_beg_geldh) = 5
        						THEN to_date(spa.fk_nn_lh_spl_sc_dat_beg_geldh, 'YYYY-MM-DD'::text)
        						ELSE to_date(spa.fk_nn_lh_spl_sc_dat_beg_geldh, 'YYYYMMDDHH24MISSUS'::text)
    						END AS begin_geldigheid_datum,
						    'standplaats'::CHARACTER VARYING(50) AS soort,
						    vba.gemeente,
						    vba.woonplaats,
						    vba.straatnaam,
						    vba.huisnummer,
						    vba.huisletter,
						    vba.huisnummer_toev,
						    vba.postcode
						from
						    vb_adres vba
						join
						    standplaats_nummeraand spa
						on
						    (spa.fk_nn_rh_nra_sc_identif = vba.na_identif)
						join
						    standplaats spl
						on
						    (spa.fk_nn_lh_spl_sc_identif = spl.sc_identif)
						where 
                spl.fk_4nra_sc_identif <> spa.fk_nn_rh_nra_sc_identif
    ) qry;
```
# VIEW v_avg_subject
volledig subject (natuurlijk en niet natuurlijk) geschoond voor avg

beschikbare kolommen:
* objectid: uniek id bruikbaar voor geoserver/arcgis,
* subject_identif: natuurlijke id van subject      
* soort: soort subject zoals natuurlijk, niet-natuurlijk enz.  
* geslachtsnaam: NULL (avg)       
* voorvoegsel: NULL (avg)      
* voornamen: NULL (avg)       
* aand_naamgebruik: NULL (avg)         
* geslachtsaand:NULL (avg)     
* naam: gelijk aan organisatie_naam
* woonadres: NULL (avg)        
* geboortedatum: NULL (avg)        
* geboorteplaats: NULL (avg)        
* overlijdensdatum: NULL (avg)        
* bsn: NULL (avg)         
* organisatie_naam: naam niet natuurlijk subject      
* rechtsvorm: geen beschrijving!  
* statutaire_zetel: geen beschrijving!      
* rsin: geen beschrijving!        
* kvk_nummer: geen beschrijving!

```            
CREATE OR REPLACE VIEW
    vb_avg_subject
    (
        objectid,
        subject_identif,
        soort,
        geslachtsnaam,
        voorvoegsel,
        voornamen,
        aand_naamgebruik,
        geslachtsaand,
        naam,
        woonadres,
        geboortedatum,
        geboorteplaats,
        overlijdensdatum,
        bsn,
        organisatie_naam,
        rechtsvorm,
        statutaire_zetel,
        rsin,
        kvk_nummer
    ) AS
SELECT
    s.objectid,
    s.subject_identif as subject_identif,
    s.soort,
    NULL::text         AS geslachtsnaam,
    NULL::text         AS voorvoegsel,
    NULL::text         AS voornamen,
    NULL::text         AS aand_naamgebruik,
    NULL::text         AS geslachtsaand,
    s.organisatie_naam AS naam,
    NULL::text         AS woonadres,
    NULL::text         AS geboortedatum,
    NULL::text         AS geboorteplaats,
    NULL::text         AS overlijdensdatum,
    NULL::text         AS bsn,
    s.organisatie_naam,
    s.rechtsvorm,
    s.statutaire_zetel,
    s.rsin::INTEGER,
    s.kvk_nummer::INTEGER
FROM
    vb_subject s;
```
# VIEW vb_kad_onrrnd_zk_adres
alle kadastrale onroerende zaken (perceel en appartementsrecht) met opgezochte verkoop datum, objectid voor arcgis en BAG adres

beschikbare kolommen:
* objectid: uniek id bruikbaar voor arcgis,
* koz_identif: natuurlijke id van perceel of appartementsrecht      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* benoemdobj_identif: gekoppeld BAG-adres (niet altijd beschikbaar, zie ook wijzigingsvoorstel Trudy van Linden (Zeeland) 19-4-2018)
* type: perceel of appartement,
* aanduiding: sectie perceelnummer,
* aanduiding2: kadgem sectie perceelnummer appartementsindex,
* sectie: geen beschrijving!,
* perceelnummer: geen beschrijving!,
* appartementsindex: geen beschrijving!,
* gemeentecode: geen beschrijving!,
* aand_soort_grootte: geen beschrijving!,
* grootte_perceel: geen beschrijving!,
* oppervlakte_geom: oppervlakte berekend uit geometrie, hoort gelijk te zijn aan grootte_perceel,
* deelperceelnummer: geen beschrijving!,
* omschr_deelperceel: geen beschrijving!,
* verkoop_datum: laatste datum gevonden akten van verkoop,
* aard_cultuur_onbebouwd: geen beschrijving!,
* bedrag: geen beschrijving!,
* koopjaar: geen beschrijving!,
* meer_onroerendgoed: geen beschrijving!,
* valutasoort: geen beschrijving!,
* loc_omschr: adres buiten BAG om meegegeven (zie ook wijzigingsvoorstel Trudy van Linden (Zeeland) 19-4-2018),
* gemeente: -,
* woonplaats: -,
* straatnaam: -,
* huisnummer: -,
* huisletter: -,
* huisnummer_toev: -,
* postcode: -,
* lon: coordinaat als WSG84,
* lon: coordinaat als WSG84,
* begrenzing_perceel: perceelvlak

```                
CREATE OR REPLACE VIEW
    vb_kad_onrrnd_zk_adres
    (
        objectid,
        koz_identif,
        begin_geldigheid,
				begin_geldigheid_datum,
        benoemdobj_identif,
        type,
        aanduiding,
        aanduiding2,
        sectie,
        perceelnummer,
        appartementsindex,
        gemeentecode,
        aand_soort_grootte,
        grootte_perceel,
        oppervlakte_geom,
        deelperceelnummer,
        omschr_deelperceel,
        verkoop_datum,
        aard_cultuur_onbebouwd,
        bedrag,
        koopjaar,
        meer_onroerendgoed,
        valutasoort,
        loc_omschr,
        aantekeningen,
    		na_identif,
    		na_status,
        gemeente,
        woonplaats,
        straatnaam,
        huisnummer,
        huisletter,
        huisnummer_toev,
        postcode,
        gebruiksdoelen,
        oppervlakte_obj,
        lon,
        lat,
        begrenzing_perceel
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    qry.identif as koz_identif,
    koz.dat_beg_geldh AS begin_geldigheid,
    to_date(koz.dat_beg_geldh, 'YYYY-MM-DD'::text) AS begin_geldigheid_datum,
    bok.fk_nn_lh_tgo_identif                       AS benoemdobj_identif,
    qry.type,
    COALESCE(qry.ka_sectie, '') || ' ' || COALESCE(qry.ka_perceelnummer, '') AS aanduiding,
    COALESCE(qry.ka_kad_gemeentecode, '') || ' ' || COALESCE(qry.ka_sectie, '') || ' ' || COALESCE(qry.ka_perceelnummer, '') || ' ' || COALESCE(qry.ka_appartementsindex, '') AS aanduiding2,
    qry.ka_sectie,
    qry.ka_perceelnummer,
    qry.ka_appartementsindex,
    qry.ka_kad_gemeentecode,
    qry.aand_soort_grootte,
    qry.grootte_perceel::INTEGER,
    st_area(begrenzing_perceel) as oppervlakte_geom,
    qry.ka_deelperceelnummer,
    qry.omschr_deelperceel,
    b.datum,
    koz.cu_aard_cultuur_onbebouwd,
    koz.ks_bedrag::INTEGER,
    koz.ks_koopjaar,
    koz.ks_meer_onroerendgoed,
    koz.ks_valutasoort,
    koz.lo_loc__omschr,
    array_to_string(
        (SELECT array_agg(('id: '::text || COALESCE(koza.kadaster_identif_aantek, ''::character varying)::text || ', '::text || 
        'aard: '::text || COALESCE(koza.aard_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'begin: '::text || COALESCE(koza.begindatum_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'beschrijving: '::text || COALESCE(koza.beschrijving_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'eind: '::text || COALESCE(koza.eindd_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'koz-id: '::text || COALESCE(koza.fk_4koz_kad_identif, 0::NUMERIC(15,0))::NUMERIC(15,0) || ', '::text || 
       'subject-id: '::text || COALESCE(koza.fk_5pes_sc_identif, ''::character varying)::text || '; '::text))
       FROM kad_onrrnd_zk_aantek koza
       WHERE koza.fk_4koz_kad_identif = koz.kad_identif), ' & ') as aantekeningen,   
    bola.na_identif,
    bola.na_status,
    bola.gemeente,
    bola.woonplaats,
    bola.straatnaam,
    bola.huisnummer::INTEGER,
    bola.huisletter,
    bola.huisnummer_toev,
    bola.postcode,
    bola.gebruiksdoelen,
    bola.oppervlakte_obj,
    st_x(st_transform(st_setsrid(st_centroid(qry.begrenzing_perceel), 28992), 4326) ) as lon,
    st_y(st_transform(st_setsrid(st_centroid(qry.begrenzing_perceel), 28992), 4326) ) as lat,
    qry.begrenzing_perceel
FROM
    (
        SELECT
            p.sc_kad_identif AS identif,
            'perceel'::CHARACTER VARYING(11)  AS type,
            p.ka_sectie,
            p.ka_perceelnummer,
            NULL::CHARACTER VARYING(4) AS ka_appartementsindex,
            p.ka_kad_gemeentecode,
            p.aand_soort_grootte,
            p.grootte_perceel,
            p.ka_deelperceelnummer,
            p.omschr_deelperceel,
            p.begrenzing_perceel
        FROM
            kad_perceel p
        UNION ALL
        SELECT
            ar.sc_kad_identif   AS identif,
            'appartement'::CHARACTER VARYING(11) AS type,
            ar.ka_sectie,
            ar.ka_perceelnummer,
            ar.ka_appartementsindex,
            ar.ka_kad_gemeentecode,
            NULL::CHARACTER VARYING(2)    AS aand_soort_grootte,
            NULL::NUMERIC(8,0)            AS grootte_perceel,
            NULL::CHARACTER VARYING(4)    AS ka_deelperceelnummer,
            NULL::CHARACTER VARYING(1120) AS omschr_deelperceel,
            kp.begrenzing_perceel
        FROM
            ((vb_util_app_re_kad_perceel v
        JOIN
            kad_perceel kp
        ON
            (((
                        v.perceel_identif)::NUMERIC = kp.sc_kad_identif)))
        JOIN
            app_re ar
        ON
            (((
                        v.app_re_identif)::NUMERIC = ar.sc_kad_identif)))) qry
JOIN
    kad_onrrnd_zk koz
ON
    (
        koz.kad_identif = qry.identif)
LEFT JOIN
    benoemd_obj_kad_onrrnd_zk bok
ON
    (
        bok.fk_nn_rh_koz_kad_identif = qry.identif)
LEFT JOIN
    vb_benoemd_obj_adres bola
ON
    bok.fk_nn_lh_tgo_identif = bola.benoemdobj_identif
LEFT JOIN
    (
        SELECT
            brondocument.ref_id,
            MAX(brondocument.datum) AS datum
        FROM
            brondocument
        WHERE
            ((
                    brondocument.omschrijving)::text = 'Akte van Koop en Verkoop'::text)
        GROUP BY
            brondocument.ref_id) b
ON
    (
        koz.kad_identif::text = b.ref_id);
```
# MATERIALIZED VIEW mb_percelenkaart

beschikbare kolommen:
* objectid: uniek id bruikbaar voor geoserver/arcgis,                                           
* koz_identif: natuurlijke id van perceel of appartementsrecht                                  
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),       
* begin_geldigheid_datum: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt), 
* type: perceel of appartement,                                                                 
* aanduiding: sectie perceelnummer,                                                             
* aanduiding2: kadgem sectie perceelnummer appartementsindex,                                   
* sectie: -,                                                                                    
* perceelnummer: -,                                                                             
* appartementsindex: -,                                                                         
* gemeentecode: -,                                                                              
* aand_soort_grootte: -,                                                                        
* grootte_perceel: -,                                                                           
* oppervlakte_geom: oppervlakte berekend uit geometrie, hoort gelijk te zijn aan grootte_perceel
* deelperceelnummer: -,                                                                         
* omschr_deelperceel: -,                                                                        
* verkoop_datum: laatste datum gevonden akten van verkoop,                                      
* aard_cultuur_onbebouwd: -,                                                                    
* bedrag: -,                                                                                    
* koopjaar: -,                                                                                  
* meer_onroerendgoed: -,                                                                        
* valutasoort: -,                                                                               
* aantekeningen: -,                                                                             
* lon: coordinaat als WSG84,                                                                    
* lon: coordinaat als WSG84,                                                                    
* begrenzing_perceel: perceelvlak                                                               


```
CREATE MATERIALIZED VIEW mb_percelenkaart AS
 SELECT row_number() OVER ()::integer AS objectid,
    qry.identif AS koz_identif,
    koz.dat_beg_geldh AS begin_geldigheid,
    to_date(koz.dat_beg_geldh, 'YYYY-MM-DD'::text) AS begin_geldigheid_datum,
    qry.type,
    (COALESCE(qry.ka_sectie, ''::character varying)::text || ' '::text) || COALESCE(qry.ka_perceelnummer, ''::character varying)::text AS aanduiding,
    (((((COALESCE(qry.ka_kad_gemeentecode, ''::character varying)::text || ' '::text) || COALESCE(qry.ka_sectie, ''::character varying)::text) || ' '::text) || COALESCE(qry.ka_perceelnummer, ''::character varying)::text) || ' '::text) || COALESCE(qry.ka_appartementsindex, ''::character varying)::text AS aanduiding2,
    qry.ka_sectie AS sectie,
    qry.ka_perceelnummer AS perceelnummer,
    qry.ka_appartementsindex AS appartementsindex,
    qry.ka_kad_gemeentecode AS gemeentecode,
    qry.aand_soort_grootte,
    qry.grootte_perceel::INTEGER,
    st_area(qry.begrenzing_perceel) AS oppervlakte_geom,
    qry.ka_deelperceelnummer AS deelperceelnummer,
    qry.omschr_deelperceel,
    b.datum AS verkoop_datum,
    koz.cu_aard_cultuur_onbebouwd AS aard_cultuur_onbebouwd,
    koz.ks_bedrag::INTEGER AS bedrag,
    koz.ks_koopjaar AS koopjaar,
    koz.ks_meer_onroerendgoed AS meer_onroerendgoed,
    koz.ks_valutasoort AS valutasoort,
    array_to_string(
        (SELECT array_agg(('id: '::text || COALESCE(koza.kadaster_identif_aantek, ''::character varying)::text || ', '::text || 
        'aard: '::text || COALESCE(koza.aard_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'begin: '::text || COALESCE(koza.begindatum_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'beschrijving: '::text || COALESCE(koza.beschrijving_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'eind: '::text || COALESCE(koza.eindd_aantek_kad_obj, ''::character varying)::text || ', '::text || 
       'koz-id: '::text || COALESCE(koza.fk_4koz_kad_identif, 0::NUMERIC(15,0))::NUMERIC(15,0) || ', '::text || 
       'subject-id: '::text || COALESCE(koza.fk_5pes_sc_identif, ''::character varying)::text || '; '::text))
       FROM kad_onrrnd_zk_aantek koza
       WHERE koza.fk_4koz_kad_identif = koz.kad_identif), ' & ') as aantekeningen,   
    st_x(st_transform(st_setsrid(st_centroid(qry.begrenzing_perceel), 28992), 4326)) AS lon,
    st_y(st_transform(st_setsrid(st_centroid(qry.begrenzing_perceel), 28992), 4326)) AS lat,
    qry.begrenzing_perceel
    FROM ( SELECT p.sc_kad_identif AS identif,
            'perceel'::character varying(11) AS type,
            p.ka_sectie,
            p.ka_perceelnummer,
            NULL::character varying(4) AS ka_appartementsindex,
            p.ka_kad_gemeentecode,
            p.aand_soort_grootte,
            p.grootte_perceel,
            p.ka_deelperceelnummer,
            p.omschr_deelperceel,
            p.begrenzing_perceel
           FROM kad_perceel p
        UNION ALL
         SELECT ar.sc_kad_identif AS identif,
            'appartement'::character varying(11) AS type,
            ar.ka_sectie,
            ar.ka_perceelnummer,
            ar.ka_appartementsindex,
            ar.ka_kad_gemeentecode,
            NULL::character varying(2) AS aand_soort_grootte,
            NULL::numeric(8,0) AS grootte_perceel,
            NULL::character varying(4) AS ka_deelperceelnummer,
            NULL::character varying(1120) AS omschr_deelperceel,
            kp.begrenzing_perceel
           FROM mb_util_app_re_kad_perceel v
             JOIN kad_perceel kp ON v.perceel_identif = kp.sc_kad_identif
             JOIN app_re ar ON v.app_re_identif::numeric = ar.sc_kad_identif) qry
     JOIN kad_onrrnd_zk koz ON koz.kad_identif = qry.identif
     LEFT JOIN ( SELECT brondocument.ref_id,
            max(brondocument.datum) AS datum
           FROM brondocument
          WHERE brondocument.omschrijving::text = 'Akte van Koop en Verkoop'::text
          GROUP BY brondocument.ref_id) b ON koz.kad_identif::text = b.ref_id::text
 WITH NO DATA;
```

# VIEW vb_util_zk_recht
zakelijk recht met opgezocht aard recht en berekend aandeel

beschikbare kolommen:
* zr_identif: natuurlijke id van zakelijk recht     
* aandeel: samenvoeging van teller en noemer (1/2),
* ar_teller: teller van aandeel,
* ar_noemer: noemer van aandeel,
* subject_identif: natuurlijk id van subject (natuurlijk of niet natuurlijk) welke rechthebbende is,
* koz_identif: natuurlijk id van kadastrale onroerende zaak (perceel of appratementsrecht) dat gekoppeld is,
* indic_betrokken_in_splitsing: geen beschrijving!,
* omschr_aard_verkregenr_recht: tekstuele omschrijving aard recht,
* fk_3avr_aand: code aard recht

```       
CREATE OR REPLACE VIEW
    vb_util_zk_recht
    (
        zr_identif,
        aandeel,
        ar_teller,
        ar_noemer,
        subject_identif,
        koz_identif,
        indic_betrokken_in_splitsing,
        omschr_aard_verkregen_recht,
        fk_3avr_aand,
        aantekeningen
    ) AS
SELECT
    zr.kadaster_identif AS zr_identif,
    ((COALESCE((zr.ar_teller)::text, ('0'::CHARACTER VARYING)::text) || ('/'::CHARACTER VARYING)::
    text) || COALESCE((zr.ar_noemer)::text, ('0'::CHARACTER VARYING)::text))::CHARACTER VARYING(20) AS aandeel,
    zr.ar_teller::INTEGER,
    zr.ar_noemer::INTEGER,
    zr.fk_8pes_sc_identif  AS subject_identif,
    zr.fk_7koz_kad_identif AS koz_identif,
    zr.indic_betrokken_in_splitsing,
    avr.omschr_aard_verkregenr_recht,
    zr.fk_3avr_aand,
    array_to_string(
        (SELECT array_agg(('id: '::text || COALESCE(zra.kadaster_identif_aantek_recht, ''::character varying)::text || ', '::text || 
        'aard: '::text || COALESCE(zra.aard_aantek_recht, ''::character varying)::text || ', '::text || 
       'begin: '::text || COALESCE(zra.begindatum_aantek_recht, ''::character varying)::text || ', '::text || 
       'beschrijving: '::text || COALESCE(zra.beschrijving_aantek_recht, ''::character varying)::text || ', '::text || 
       'eind: '::text || COALESCE(zra.eindd_aantek_recht, ''::character varying)::text || ', '::text || 
       'zkr-id: '::text || COALESCE(zra.fk_5zkr_kadaster_identif, ''::character varying)::text || ', '::text || 
       'subject-id: '::text || COALESCE(zra.fk_6pes_sc_identif, ''::character varying)::text || '; '::text))
       FROM zak_recht_aantek zra
       WHERE zra.fk_5zkr_kadaster_identif = zr.kadaster_identif), '&& ') as aantekeningen    
FROM
    (zak_recht zr
JOIN
    aard_verkregen_recht avr
ON
    (((
                zr.fk_3avr_aand)::text = (avr.aand)::text)));
```
# VIEW vb_zr_rechth
alle zakelijke rechten met rechthebbenden en referentie naar kadastraal onroerende zaak (perceel of appartementsrecht)

beschikbare kolommen:
* objectid: uniek id bruikbaar voor geoserver/arcgis,
* zr_identif: natuurlijke id van zakelijk recht (alleen rechten met een subject worden opgenomen in deze view, zie ook wijzigingsvoorstel Trudy van Linden (Zeeland) 19-4-2018)
* subject_identif: natuurlijk id van subject (natuurlijk of niet natuurlijk) welke rechthebbende is,
* koz_identif: natuurlijk id van kadastrale onroerende zaak (perceel of appratementsrecht) dat gekoppeld is,
* aandeel: samenvoeging van teller en noemer (1/2),
* omschr_aard_verkregenr_recht: tekstuele omschrijving aard recht,
* indic_betrokken_in_splitsing: geen beschrijving!,
* soort: soort subject zoals natuurlijk, niet-natuurlijk enz.  
* geslachtsnaam: geen beschrijving!       
* voorvoegsel: geen beschrijving!     
* voornamen: geen beschrijving!     
* aand_naamgebruik:
        - E (= Eigen geslachtsnaam)
        - N (=Geslachtsnaam echtgenoot/geregistreerd partner na eigen geslachtsnaam)
        - P (= Geslachtsnaam echtgenoot/geregistreerd partner)
        - V (= Geslachtsnaam evhtgenoot/geregistreerd partner voor eigen geslachtsnaam)        
* geslachtsaand: M/V   
* naam: samengestelde naam bruikbaar voor natuurlijke en niet-natuurlijke subjecten
* woonadres: meegeleverd adres buiten BAG koppeling om      
* geboortedatum: geen beschrijving!       
* geboorteplaats: geen beschrijving!       
* overlijdensdatum: geen beschrijving!       
* bsn: geen beschrijving!       
* organisatie_naam: naam niet natuurlijk subject      
* rechtsvorm: geen beschrijving!  
* statutaire_zetel: geen beschrijving!      
* rsin: geen beschrijving!        
* kvk_nummer: geen beschrijving!

```                
CREATE OR REPLACE VIEW
    vb_zr_rechth
    (
        objectid,
        zr_identif,
        subject_identif,
        koz_identif,
        aandeel,
        omschr_aard_verkregen_recht,
        indic_betrokken_in_splitsing,
        aantekeningen,
        soort,
        geslachtsnaam,
        voorvoegsel,
        voornamen,
        aand_naamgebruik,
        geslachtsaand,
        naam,
        woonadres,
        geboortedatum,
        geboorteplaats,
        overlijdensdatum,
        bsn,
        organisatie_naam,
        rechtsvorm,
        statutaire_zetel,
        rsin,
        kvk_nummer
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    uzr.zr_identif as zr_identif,
    uzr.subject_identif,
    uzr.koz_identif,
    uzr.aandeel,
    uzr.omschr_aard_verkregen_recht,
    uzr.indic_betrokken_in_splitsing,
    uzr.aantekeningen,
    vs.soort,
    vs.geslachtsnaam,
    vs.voorvoegsel,
    vs.voornamen,
    vs.aand_naamgebruik,
    vs.geslachtsaand,
    vs.naam,
    vs.woonadres,
    vs.geboortedatum,
    vs.geboorteplaats,
    vs.overlijdensdatum,
    vs.bsn::INTEGER,
    vs.organisatie_naam,
    vs.rechtsvorm,
    vs.statutaire_zetel,
    vs.rsin::INTEGER,
    vs.kvk_nummer::INTEGER
FROM
    (vb_util_zk_recht uzr
JOIN
    vb_subject vs
ON
    (((
                uzr.subject_identif)::text = (vs.subject_identif)::text)));
```
# VIEW vb_avg_zr_rechth
alle zakelijke rechten met voor avg geschoonde rechthebbenden en referentie naar kadastraal onroerende zaak (perceel of appartementsrecht)

beschikbare kolommen:
* objectid: uniek id bruikbaar voor geoserver/arcgis,
* zr_identif: natuurlijke id van zakelijk recht     
* subject_identif: natuurlijk id van subject (natuurlijk of niet natuurlijk) welke rechthebbende is,
* koz_identif: natuurlijk id van kadastrale onroerende zaak (perceel of appratementsrecht) dat gekoppeld is,
* aandeel: samenvoeging van teller en noemer (1/2),
* omschr_aard_verkregenr_recht: tekstuele omschrijving aard recht,
* indic_betrokken_in_splitsing: geen beschrijving!,
* soort: soort subject zoals natuurlijk, niet-natuurlijk enz.  
* geslachtsnaam: NULL (avg)       
* voorvoegsel: NULL (avg)      
* voornamen: NULL (avg)       
* aand_naamgebruik: NULL (avg)         
* geslachtsaand:NULL (avg)     
* naam: gelijk aan organisatie_naam
* woonadres: NULL (avg)        
* geboortedatum: NULL (avg)        
* geboorteplaats: NULL (avg)        
* overlijdensdatum: NULL (avg)        
* bsn: NULL (avg)         
* organisatie_naam: naam niet natuurlijk subject      
* rechtsvorm: geen beschrijving!  
* statutaire_zetel: geen beschrijving!      
* rsin: geen beschrijving!        
* kvk_nummer: geen beschrijving!

```                
CREATE OR REPLACE VIEW
    vb_avg_zr_rechth
    (
        objectid,
        zr_identif,
        subject_identif,
        koz_identif,
        aandeel,
        omschr_aard_verkregen_recht,
        indic_betrokken_in_splitsing,
        aantekeningen,
        soort,
        geslachtsnaam,
        voorvoegsel,
        voornamen,
        aand_naamgebruik,
        geslachtsaand,
        naam,
        woonadres,
        geboortedatum,
        geboorteplaats,
        overlijdensdatum,
        bsn,
        organisatie_naam,
        rechtsvorm,
        statutaire_zetel,
        rsin,
        kvk_nummer
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    uzr.zr_identif as zr_identif,
    uzr.subject_identif,
    uzr.koz_identif,
    uzr.aandeel,
    uzr.omschr_aard_verkregen_recht,
    uzr.indic_betrokken_in_splitsing,
    uzr.aantekeningen,
    vs.soort,
    vs.geslachtsnaam,
    vs.voorvoegsel,
    vs.voornamen,
    vs.aand_naamgebruik,
    vs.geslachtsaand,
    vs.naam,
    vs.woonadres,
    vs.geboortedatum,
    vs.geboorteplaats,
    vs.overlijdensdatum,
    vs.bsn,
    vs.organisatie_naam,
    vs.rechtsvorm,
    vs.statutaire_zetel,
    vs.rsin::INTEGER,
    vs.kvk_nummer::INTEGER
FROM
    (vb_util_zk_recht uzr
JOIN
    vb_avg_subject vs
ON
    (((
                uzr.subject_identif)::text = (vs.subject_identif)::text)));
```
# VIEW vb_koz_rechth
kadastrale percelen een appartementsrechten met rechten en rechthebbenden en objectid voor arcgis

beschikbare kolommen:
* objectid: uniek id bruikbaar voor arcgis,
* koz_identif: natuurlijke id van perceel of appartementsrecht      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* type: perceel of appartement,
* aanduiding: sectie perceelnummer,
* aanduiding2: kadgem sectie perceelnummer appartementsindex,
* sectie: geen beschrijving!,
* perceelnummer: geen beschrijving!,
* appartementsindex: geen beschrijving!,
* gemeentecode: geen beschrijving!,
* aand_soort_grootte: geen beschrijving!,
* grootte_perceel: geen beschrijving!,
* oppervlakte_geom: oppervlakte berekend uit geometrie, hoort gelijk te zijn aan grootte_perceel,
* deelperceelnummer: geen beschrijving!,
* omschr_deelperceel: geen beschrijving!,
* verkoop_datum: laatste datum gevonden akten van verkoop,
* aard_cultuur_onbebouwd: geen beschrijving!,
* bedrag: geen beschrijving!,
* koopjaar: geen beschrijving!,
* meer_onroerendgoed: geen beschrijving!,
* valutasoort: geen beschrijving!,
* zr_identif: natuurlijk id van zakelijk recht,
* loc_omschr: adres buiten BAG om meegegeven,
* subject_identif: natuurlijk id van rechthebbende,
* aandeel: samenvoeging van teller en noemer (1/2),
* omschr_aard_verkregenr_recht: tekstuele omschrijving aard recht,
* indic_betrokken_in_splitsing: geen beschrijving!,
* soort: soort subject zoals natuurlijk, niet-natuurlijk enz.  
* geslachtsnaam: geen beschrijving!       
* voorvoegsel: geen beschrijving!     
* voornamen: geen beschrijving!     
* aand_naamgebruik:
        - E (= Eigen geslachtsnaam)
        - N (=Geslachtsnaam echtgenoot/geregistreerd partner na eigen geslachtsnaam)
        - P (= Geslachtsnaam echtgenoot/geregistreerd partner)
        - V (= Geslachtsnaam evhtgenoot/geregistreerd partner voor eigen geslachtsnaam)        
* geslachtsaand: M/V   
* naam: samengestelde naam bruikbaar voor natuurlijke en niet-natuurlijke subjecten
* woonadres: meegeleverd adres buiten BAG koppeling om      
* geboortedatum: geen beschrijving!       
* geboorteplaats: geen beschrijving!       
* overlijdensdatum: geen beschrijving!       
* bsn: geen beschrijving!       
* organisatie_naam: naam niet natuurlijk subject      
* rechtsvorm: geen beschrijving!  
* statutaire_zetel: geen beschrijving!      
* rsin: geen beschrijving!        
* kvk_nummer: geen beschrijving!
* gemeente: -,
* woonplaats: -,
* straatnaam: -,
* huisnummer: -,
* huisletter: -,
* huisnummer_toev: -,
* postcode: -,
* lon: coordinaat als WSG84,
* lon: coordinaat als WSG84,
* begrenzing_perceel: perceelvlak

```                
CREATE OR REPLACE VIEW
    vb_koz_rechth
    (
        objectid,
        koz_identif,
        begin_geldigheid,
				begin_geldigheid_datum,
        type,
        aanduiding,
        aanduiding2,
        sectie,
        perceelnummer,
        appartementsindex,
        gemeentecode,
        aand_soort_grootte,
        grootte_perceel,
        oppervlakte_geom,
        deelperceelnummer,
        omschr_deelperceel,
        verkoop_datum,
        aard_cultuur_onbebouwd,
        bedrag,
        koopjaar,
        meer_onroerendgoed,
        valutasoort,
        loc_omschr,
        zr_identif,
        subject_identif,
        aandeel,
        omschr_aard_verkregen_recht,
        indic_betrokken_in_splitsing,
        soort,
        geslachtsnaam,
        voorvoegsel,
        voornamen,
        aand_naamgebruik,
        geslachtsaand,
        naam,
        woonadres,
        geboortedatum,
        geboorteplaats,
        overlijdensdatum,
        bsn,
        organisatie_naam,
        rechtsvorm,
        statutaire_zetel,
        rsin,
        kvk_nummer,
        aantekeningen,
        gemeente,
        woonplaats,
        straatnaam,
        huisnummer,
        huisletter,
        huisnummer_toev,
        postcode,
        lon,
        lat,
        begrenzing_perceel
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    koz.koz_identif,
    koz.begin_geldigheid,
    to_date(koz.begin_geldigheid, 'YYYY-MM-DD'::text) AS begin_geldigheid_datum,
    koz.type,
    COALESCE(koz.sectie, '') || ' ' || COALESCE(koz.perceelnummer, '') AS aanduiding,
    COALESCE(koz.gemeentecode, '') || ' ' || COALESCE(koz.sectie, '') || ' ' || COALESCE(koz.perceelnummer, '') || ' ' || COALESCE(koz.appartementsindex, '') AS aanduiding2,
    koz.sectie,
    koz.perceelnummer,
    koz.appartementsindex,
    koz.gemeentecode,
    koz.aand_soort_grootte,
    koz.grootte_perceel::INTEGER,
    koz.oppervlakte_geom as oppervlakte_geom,
    koz.deelperceelnummer,
    koz.omschr_deelperceel,
    koz.verkoop_datum,
    koz.aard_cultuur_onbebouwd,
    koz.bedrag::INTEGER,
    koz.koopjaar,
    koz.meer_onroerendgoed,
    koz.valutasoort,
    koz.loc_omschr,
    zrr.zr_identif,
    zrr.subject_identif,
    zrr.aandeel,
    zrr.omschr_aard_verkregen_recht,
    zrr.indic_betrokken_in_splitsing,
    zrr.soort,
    zrr.geslachtsnaam,
    zrr.voorvoegsel,
    zrr.voornamen,
    zrr.aand_naamgebruik,
    zrr.geslachtsaand,
    zrr.naam,
    zrr.woonadres,
    zrr.geboortedatum,
    zrr.geboorteplaats,
    zrr.overlijdensdatum,
    zrr.bsn::INTEGER,
    zrr.organisatie_naam,
    zrr.rechtsvorm,
    zrr.statutaire_zetel,
    zrr.rsin::INTEGER,
    zrr.kvk_nummer::INTEGER,
    zrr.aantekeningen,
    koz.gemeente,
    koz.woonplaats,
    koz.straatnaam,
    koz.huisnummer::INTEGER,
    koz.huisletter,
    koz.huisnummer_toev,
    koz.postcode,
    koz.lon,
    koz.lat,
    koz.begrenzing_perceel
FROM
    (vb_zr_rechth zrr
RIGHT JOIN
    vb_kad_onrrnd_zk_adres koz
ON
    ((
            zrr.koz_identif = koz.koz_identif)));
```
# VIEW vb_avg_koz_rechth
kadastrale percelen een appartementsrechten met rechten en rechthebbenden geschoond voor avg en objectid voor arcgis

beschikbare kolommen:
* objectid: uniek id bruikbaar voor arcgis,
* koz_identif: natuurlijke id van perceel of appartementsrecht      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* type: perceel of appartement,
* aanduiding: sectie perceelnummer,
* aanduiding2: kadgem sectie perceelnummer appartementsindex,
* sectie: geen beschrijving!,
* perceelnummer: geen beschrijving!,
* appartementsindex: geen beschrijving!,
* gemeentecode: geen beschrijving!,
* aand_soort_grootte: geen beschrijving!,
* grootte_perceel: geen beschrijving!,
* oppervlakte_geom: oppervlakte berekend uit geometrie, hoort gelijk te zijn aan grootte_perceel,
* deelperceelnummer: geen beschrijving!,
* omschr_deelperceel: geen beschrijving!,
* verkoop_datum: laatste datum gevonden akten van verkoop,
* aard_cultuur_onbebouwd: geen beschrijving!,
* bedrag: geen beschrijving!,
* koopjaar: geen beschrijving!,
* meer_onroerendgoed: geen beschrijving!,
* valutasoort: geen beschrijving!,
* loc_omschr: adres buiten BAG om meegegeven,
* zr_identif: natuurlijk id van zakelijk recht,
* subject_identif: natuurlijk id van rechthebbende,
* aandeel: samenvoeging van teller en noemer (1/2),
* omschr_aard_verkregenr_recht: tekstuele omschrijving aard recht,
* indic_betrokken_in_splitsing: geen beschrijving!,
* soort: soort subject zoals natuurlijk, niet-natuurlijk enz.  
* geslachtsnaam: NULL (avg)       
* voorvoegsel: NULL (avg)      
* voornamen: NULL (avg)       
* aand_naamgebruik: NULL (avg)         
* geslachtsaand:NULL (avg)     
* naam: gelijk aan organisatie_naam
* woonadres: NULL (avg)        
* geboortedatum: NULL (avg)        
* geboorteplaats: NULL (avg)        
* overlijdensdatum: NULL (avg)        
* bsn: NULL (avg)         
* organisatie_naam: naam niet natuurlijk subject      
* rechtsvorm: geen beschrijving!  
* statutaire_zetel: geen beschrijving!      
* rsin: geen beschrijving!        
* kvk_nummer: geen beschrijving!
* gemeente: -,
* woonplaats: -,
* straatnaam: -,
* huisnummer: -,
* huisletter: -,
* huisnummer_toev: -,
* postcode: -,
* lon: coordinaat als WSG84,
* lat: coordinaat als WSG84,
* begrenzing_perceel: perceelvlak

```            
CREATE OR REPLACE VIEW
    vb_avg_koz_rechth
    (
        objectid,
        koz_identif,
        begin_geldigheid,
				begin_geldigheid_datum,
        type,
        aanduiding,
        aanduiding2,
        sectie,
        perceelnummer,
        appartementsindex,
        gemeentecode,
        aand_soort_grootte,
        grootte_perceel,
        oppervlakte_geom,
        deelperceelnummer,
        omschr_deelperceel,
        verkoop_datum,
        aard_cultuur_onbebouwd,
        bedrag,
        koopjaar,
        meer_onroerendgoed,
        valutasoort,
        loc_omschr,
        zr_identif,
        subject_identif,
        aandeel,
        omschr_aard_verkregen_recht,
        indic_betrokken_in_splitsing,
        soort,
        geslachtsnaam,
        voorvoegsel,
        voornamen,
        aand_naamgebruik,
        geslachtsaand,
        naam,
        woonadres,
        geboortedatum,
        geboorteplaats,
        overlijdensdatum,
        bsn,
        organisatie_naam,
        rechtsvorm,
        statutaire_zetel,
        rsin,
        kvk_nummer,
        aantekeningen,
        gemeente,
        woonplaats,
        straatnaam,
        huisnummer,
        huisletter,
        huisnummer_toev,
        postcode,
        lon,
        lat,
        begrenzing_perceel
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    koz.koz_identif as koz_identif,
    koz.begin_geldigheid,
    to_date(koz.begin_geldigheid, 'YYYY-MM-DD'::text) AS begin_geldigheid_datum,
    koz.type,
    COALESCE(koz.sectie, '') || ' ' || COALESCE(koz.perceelnummer, '') AS aanduiding,
    COALESCE(koz.gemeentecode, '') || ' ' || COALESCE(koz.sectie, '') || ' ' || COALESCE(koz.perceelnummer, '') || ' ' || COALESCE(koz.appartementsindex, '') AS aanduiding2,
    koz.sectie,
    koz.perceelnummer,
    koz.appartementsindex,
    koz.gemeentecode,
    koz.aand_soort_grootte,
    koz.grootte_perceel::INTEGER,
    koz.oppervlakte_geom,
    koz.deelperceelnummer,
    koz.omschr_deelperceel,
    koz.verkoop_datum,
    koz.aard_cultuur_onbebouwd,
    koz.bedrag::INTEGER,
    koz.koopjaar,
    koz.meer_onroerendgoed,
    koz.valutasoort,
    koz.loc_omschr,
    zrr.zr_identif,
    zrr.subject_identif,
    zrr.aandeel,
    zrr.omschr_aard_verkregen_recht,
    zrr.indic_betrokken_in_splitsing,
    zrr.soort,
    zrr.geslachtsnaam,
    zrr.voorvoegsel,
    zrr.voornamen,
    zrr.aand_naamgebruik,
    zrr.geslachtsaand,
    zrr.naam,
    zrr.woonadres,
    zrr.geboortedatum,
    zrr.geboorteplaats,
    zrr.overlijdensdatum,
    zrr.bsn,
    zrr.organisatie_naam,
    zrr.rechtsvorm,
    zrr.statutaire_zetel,
    zrr.rsin::INTEGER,
    zrr.kvk_nummer::INTEGER,
    zrr.aantekeningen,
    koz.gemeente,
    koz.woonplaats,
    koz.straatnaam,
    koz.huisnummer::INTEGER,
    koz.huisletter,
    koz.huisnummer_toev,
    koz.postcode,
    koz.lon,
    koz.lat,
    koz.begrenzing_perceel
FROM
    (vb_avg_zr_rechth zrr
RIGHT JOIN
    vb_kad_onrrnd_zk_adres koz
ON
    ((
            zrr.koz_identif = koz.koz_identif)));
```
# VIEW vb_kad_onrrnd_zk_archief
Nieuwste gearchiveerde versie van ieder kadastrale onroerende zaak (perceel en appartementsrecht) met objectid voor geoserver/arcgis en historische relatie

beschikbare kolommen:
* objectid: uniek id bruikbaar voor geoserver/arcgis,
* koz_identif: natuurlijke id van perceel of appartementsrecht      
* begin_geldigheid: datum wanneer dit object geldig geworden is (ontstaat of bijgewerkt),
* eind_geldigheid: datum wanneer dit object ongeldig geworden is,
* type: perceel of appartement,
* sectie: -,
* aanduiding: sectie perceelnummer,
* aanduiding2: kadgem sectie perceelnummer appartementsindex,
* perceelnummer: -,
* appartementsindex: -,
* gemeentecode: -,
* aand_soort_grootte: -,
* grootte_perceel: -,
* deelperceelnummer: -,
* omschr_deelperceel: -,
* aard_cultuur_onbebouwd: -,
* bedrag: -,
* koopjaar: -,
* meer_onroerendgoed: -,
* valutasoort: -,
* loc_omschr: adres buiten BAG om meegegeven,
* overgegaan_in: natuurlijk id van kadastrale onroerende zaak waar dit object in is overgegaan,
* begrenzing_perceel: perceelvlak
```
CREATE OR REPLACE VIEW
    vb_kad_onrrnd_zk_archief
    (
        objectid,
        koz_identif,
        begin_geldigheid,
				begin_geldigheid_datum,
        eind_geldigheid,
				eind_geldigheid_datum,
        type,
        aanduiding,
        aanduiding2,
        sectie,
        perceelnummer,
        appartementsindex,
        gemeentecode,
        aand_soort_grootte,
        grootte_perceel,
        deelperceelnummer,
        omschr_deelperceel,
        aard_cultuur_onbebouwd,
        bedrag,
        koopjaar,
        meer_onroerendgoed,
        valutasoort,
        loc_omschr,
        overgegaan_in,
        begrenzing_perceel
    ) AS
SELECT
    (row_number() OVER ())::INTEGER AS objectid,
    qry.identif as koz_identif,
    koza.dat_beg_geldh AS begin_geldigheid,
    to_date(koza.dat_beg_geldh, 'YYYY-MM-DD'::text) AS begin_geldigheid_datum,
    koza.datum_einde_geldh AS eind_geldigheid,
    to_date(koza.datum_einde_geldh, 'YYYY-MM-DD'::text) AS eind_geldigheid_datum,
    qry.type,
    (((COALESCE(qry.ka_sectie, ''::CHARACTER VARYING))::text || ' '::text) || (COALESCE
    (qry.ka_perceelnummer, ''::CHARACTER VARYING))::CHARACTER VARYING(6)) AS aanduiding,
    (((((((COALESCE(qry.ka_kad_gemeentecode, ''::CHARACTER VARYING))::text || ' '::text) ||
    (COALESCE(qry.ka_sectie, ''::CHARACTER VARYING))::text) || ' '::text) || (COALESCE
    (qry.ka_perceelnummer, ''::CHARACTER VARYING))::text) || ' '::text) || (COALESCE
    (qry.ka_appartementsindex, ''::CHARACTER VARYING))::CHARACTER VARYING(20)) AS aanduiding2,
    qry.ka_sectie                                             AS sectie,
    qry.ka_perceelnummer                                      AS perceelnummer,
    qry.ka_appartementsindex                                  AS appartementsindex,
    qry.ka_kad_gemeentecode                                   AS gemeentecode,
    qry.aand_soort_grootte,
    qry.grootte_perceel::INTEGER,
    qry.ka_deelperceelnummer AS deelperceelnummer,
    qry.omschr_deelperceel,
    koza.cu_aard_cultuur_onbebouwd AS aard_cultuur_onbebouwd,
    koza.ks_bedrag::INTEGER                 AS bedrag,
    koza.ks_koopjaar               AS koopjaar,
    koza.ks_meer_onroerendgoed     AS meer_onroerendgoed,
    koza.ks_valutasoort            AS valutasoort,
    koza.lo_loc__omschr            AS loc_omschr,
    kozhr.fk_sc_lh_koz_kad_identif AS overgegaan_in,
    qry.begrenzing_perceel::geometry(MULTIPOLYGON,28992)
FROM
    (
        SELECT
            pa.sc_kad_identif   AS identif,
            pa.sc_dat_beg_geldh AS dat_beg_geldh,
            'perceel'::CHARACTER VARYING(11)     AS type,
            pa.ka_sectie,
            pa.ka_perceelnummer,
            NULL::CHARACTER VARYING(4) AS ka_appartementsindex,
            pa.ka_kad_gemeentecode,
            pa.aand_soort_grootte,
            pa.grootte_perceel,
            pa.ka_deelperceelnummer,
            pa.omschr_deelperceel,
            pa.begrenzing_perceel
        FROM
            kad_perceel_archief pa
        UNION ALL
        SELECT
            ara.sc_kad_identif   AS identif,
            ara.sc_dat_beg_geldh AS dat_beg_geldh,
            'appartement'::CHARACTER VARYING(11)  AS type,
            ara.ka_sectie,
            ara.ka_perceelnummer,
            ara.ka_appartementsindex,
            ara.ka_kad_gemeentecode,
            NULL::CHARACTER VARYING(2)    AS aand_soort_grootte,
            NULL::NUMERIC(8,0)            AS grootte_perceel,
            NULL::CHARACTER VARYING(4)    AS ka_deelperceelnummer,
            NULL::CHARACTER VARYING(1120) AS omschr_deelperceel,
            NULL                          AS begrenzing_perceel
        FROM
            app_re_archief ara ) qry
JOIN
    kad_onrrnd_zk_archief koza
ON
    koza.kad_identif = qry.identif
AND qry.dat_beg_geldh = koza.dat_beg_geldh
JOIN
    (
        SELECT
            ikoza.kad_identif,
            MAX(ikoza.dat_beg_geldh) bdate
        FROM
            kad_onrrnd_zk_archief ikoza
        GROUP BY
            ikoza.kad_identif ) nqry
ON
    nqry.kad_identif = koza.kad_identif
AND nqry.bdate = koza.dat_beg_geldh
LEFT JOIN
    kad_onrrnd_zk_his_rel kozhr
ON
    (
        kozhr.fk_sc_rh_koz_kad_identif = koza.kad_identif)
ORDER BY
    bdate DESC ;
```
# VIEW vb_vestg_naam

Lijst met vestigingen met namen (meerdere namen leiden tot meerdere regels)

beschikbare kolommen:
* naam: -,
* kvk_nummer: -,
* mac_datum_aanvang: -,
* prs_identif: -,
* ondrnmng_datum_aanvang: -,
* vestg_identif: -,
* activiteit_omschr: -,
* vestg_datum_aanvang: -,
* fulltime_werkzame_personen: -,
* typering: commercieel of niet,
* indicatie_hoofdactiviteit: altijd 1 want alleen hoofdactiviteit wordt getoond,
* sbi_code: -,
* sbi_omschr: -

Deze view werkt pas nadat fk_17mac_kvk_nummer in vestg correct wordt gevuld.

``` 
-- Deze view werkt pas nadat
-- fk_17mac_kvk_nummer in vestg correct wordt gevuld
-- CvL 28-5-2018
CREATE VIEW
    vb_vestg_naam
    (
        naam,
        kvk_nummer,
        mac_datum_aanvang,
        prs_identif,
        ondrnmng_datum_aanvang,
        sc_identif,
        activiteit_omschr,
        vestg_datum_aanvang,
        fulltime_werkzame_personen,
        typering,
        indicatie_hoofdactiviteit,
        sbi_code,
        sbi_omschr
    ) AS
SELECT
    vestg_naam.naam,
    maatschapp_activiteit.kvk_nummer,
    to_date((maatschapp_activiteit.datum_aanvang)::text, 'YYYYMMDDHH24MISSUS'::text) AS
                                                mac_datum_aanvang,
    maatschapp_activiteit.fk_4pes_sc_identif                            AS prs_identif,
    to_date((ondrnmng.datum_aanvang)::text, 'YYYYMMDDHH24MISSUS'::text) AS ondrnmng_datum_aanvang,
    vestg.sc_identif,
    vestg.activiteit_omschr,
    to_date((vestg.datum_aanvang)::text, 'YYYYMMDDHH24MISSUS'::text) AS vestg_datum_aanvang,
    vestg.fulltime_werkzame_mannen                                   AS fulltime_werkzame_personen,
    vestg.typering,
    vestg_activiteit.indicatie_hoofdactiviteit,
    vestg_activiteit.fk_sbi_activiteit_code AS sbi_code,
    sbi_activiteit.omschr                   AS sbi_omschr
FROM
    (((((maatschapp_activiteit
LEFT JOIN
    ondrnmng
ON
    ((
            ondrnmng.kvk_nummer = maatschapp_activiteit.fk_3ond_kvk_nummer)))
JOIN
    vestg
ON
    ((
            maatschapp_activiteit.kvk_nummer = vestg.fk_17mac_kvk_nummer)))
LEFT JOIN
    vestg_naam
ON
    (((
                vestg.sc_identif)::text = (vestg_naam.fk_ves_sc_identif)::text)))
LEFT JOIN
    vestg_activiteit
ON
    ((((
                    vestg.sc_identif)::text = (vestg_activiteit.fk_vestg_nummer)::text)
        AND (
                vestg_activiteit.indicatie_hoofdactiviteit = (1)::NUMERIC))))
JOIN
    sbi_activiteit
ON
    (((
                vestg_activiteit.fk_sbi_activiteit_code)::text = (sbi_activiteit.sbi_code)::text)))
    ;        
```             
                                                                                                                                                                           