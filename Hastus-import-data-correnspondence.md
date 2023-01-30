Data format when importing from hastus is the following

```mermaid
erDiagram

    ApplicationRecord {
        hastusversio vsc_exp_ver
        pvm JobDate
        aika md_job_time
    }

    BookingRecord {
        booking vsc_booking
        kuvaus vsc_booking_desc
        aikataulunimi vsc_name
        pvmTyyppi md_vsc_sched_type
        alkuPvm VscSumStartDate
        loppuPvm VscSumEndDate
        liikennointisopimus md_vsc_controct
    }

    VehicleScheduleRecord {
        aikataulunimi vsc_name
        pvmTyyppi md_vsc_sched_type
        versionumero vsc_scenario
        alkuPvm VscSumStartDate
        loppuPvm VscSumEndDate
        muokkausTimeStamp md_vsc_time_stamp
    }

    BlockRecord {
        vuoron_sis_numero blk_int_number
        block_number blk_number
        nth_in_task blk_sequence
        hastusPaikka md_blk_place_start
        hastusPaikka md_blk_place_end
        linja blk_route
        valmisteluaika blk_prep_out_user
        valmisteluaika blk_prep_in_user
        aikataulutyyppi blk_vehicle_group
    }

    TripRecord {
        liikennointisopimus md_vsc_contract
        vuoron_sis_numero blk_int_number
        lahdon_sis_numero trp_int_number
        vuoron_numero trp_number
        lahto_tyyppi trp_pro_typ
        linja trp_route
        naytetty_linja trp_route_public
        varianttitunnus md_trp_via_variant
        lahtoaika trp_time_start
        loppuaika trp_time_end
        kesto Duration
        terminaaliaika trp_lay_min_start
        elpymisaika trp_lay_min_end
        pituus trp_distance
        paivatyyppi md_trp_note
        lisainfo md_trp_second_note
        suunta trp_direction
        kalustotyyppi md_trp_vehicle_group_1
        kalustopakko trp_veh_grp_mandatory
        varalahto? md_trp_vara
        lisalahto? md_trp_lisa
    }

    TripStopRecord {
        lahdon_sis_numero trp_int_number
        hastuspaikka md_tstp_place
        pysakkiId tstp_stop_id
        ohitusaika md_tstp_pass_time
        etaisyys_edelliselta tstp_distance
        pysakkityyppi md_tstp_stopcode
        ajantasaustysakki? ttp_note
    }

    ApplicationRecord ||--|| BookingRecord : ""
    BookingRecord ||--|| VehicleScheduleRecord : ""
    VehicleScheduleRecord ||--o{ BlockRecord : ""
    BlockRecord ||--o{ TripRecord : ""
    TripRecord ||--o{ TripStopRecord : ""

```

Our current database model

```mermaid
erDiagram
vehicle_schedule_frame {
string name_i18n
date validity_start
date validity_end
}

    vehicle_service

    day_type

    block

    vehicle_journey

    timetabled_passing_time {
        time arrival_time
        time departure_time
    }

    scheduled_stop_point_in_journey_pattern_ref {
        string scheduled_stop_point_label
        ref scheduled_stop_point_label_passing
    }

    journey_pattern_ref

    vehicle_schedule_frame ||--o{ vehicle_service : ""
    vehicle_service }|--|{ day_type : ""
    vehicle_service ||--o{ block : ""
    block ||--o{ vehicle_journey : ""
    vehicle_journey ||--o{ timetabled_passing_time : ""
    journey_pattern_ref }o--o{ block : ""
    journey_pattern_ref ||--|| scheduled_stop_point_in_journey_pattern_ref : ""
    scheduled_stop_point_in_journey_pattern_ref ||--o{ timetabled_passing_time : ""

```

Data mapping correspondencies:

```mermaid
sequenceDiagram

    BookingRecord->>vehicle_schedule_frame: vsc_booking -> kansion nimi
    BookingRecord->>vehicle_schedule_frame: vsc_booking_desc -> aikataulun kuvaus
    BookingRecord->>vehicle_schedule_frame: VscSumStartDate -> validity_start
    BookingRecord->>vehicle_schedule_frame: VscSumEndDate -> validity_end
    BookingRecord->>vehicle_schedule_frame: md_vsc_controct -> sopimustiedot?
    BookingRecord->>vehicle_service: md_vsc_sched_type -> päivämäärätyyppi

```

```mermaid
sequenceDiagram

    BlockRecord->>block: md_blk_place_start -> start hastus place?
    BlockRecord->>block: md_blk_place_end -> end hastus place?
    BlockRecord->>block: blk_route -> main line
    BlockRecord->>block: blk_prep_out_user -> preparing time at start
    BlockRecord->>block: blk_prep_in_user -> preparing time at end
    BlockRecord->>block: blk_vehicle_group -> vehicle type (int)
    BlockRecord->>vehicle_service: blk_number -> vehicle_service_id
    BlockRecord->>vehicle_service: blk_number -> label?

```

```mermaid
sequenceDiagram

    TripRecord->>vehicle_journey: md_vsc_contract -> sopimustiedot?
    TripRecord->>vehicle_journey: trp_number -> lähdön numero
    TripRecord->>vehicle_journey: trp_pro_typ -> lähdön tyyppi
    TripRecord->>vehicle_journey: trp_route -> line
    TripRecord->>vehicle_journey: trp_route_public -> line displayed name
    TripRecord->>vehicle_journey: md_trp_via_variant -> route via variant
    TripRecord->>vehicle_journey: trp_time_start -> start time
    TripRecord->>vehicle_journey: trp_time_end -> end time
    TripRecord->>vehicle_journey: Duration -> duration
    TripRecord->>vehicle_journey: trp_lay_min_start
    TripRecord->>vehicle_journey: trp_lay_min_end
    TripRecord->>vehicle_journey: trp_distance -> total distance
    TripRecord->>vehicle_journey: md_trp_note -> day type note
    TripRecord->>vehicle_journey: md_trp_second_note -> trip note 2?
    TripRecord->>vehicle_journey: trp_direction -> direction
    TripRecord->>vehicle_journey: md_trp_vehicle_group_1 -> vehicle type
    TripRecord->>vehicle_journey: trp_veh_grp_mandatory -> is vehicle type mandatory
    TripRecord->>vehicle_journey: md_trp_vara -> varalähtö?
    TripRecord->>vehicle_journey: md_trp_lisa -> lisälähtö?

```

```mermaid
sequenceDiagram

    TripStopRecord->>timetabled_passing_time: md_tstp_place -> hastuspaikka
    TripStopRecord->>timetabled_passing_time: tstp_stop_id -> stop id
    TripStopRecord->>timetabled_passing_time: md_tstp_pass_time -> arrival_time
    TripStopRecord->>timetabled_passing_time: tstp_distance -> distance from previous stop
    TripStopRecord->>timetabled_passing_time: md_tstp_stopcode -> pysäkin tyyppi
    TripStopRecord->>timetabled_passing_time: ttp_note -> ajantasauspysäkkitiedot

```
