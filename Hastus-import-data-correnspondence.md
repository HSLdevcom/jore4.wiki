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
        string blk_int_number
        string blk_number
        string blk_sequence
        string md_blk_place_start
        string md_blk_place_end
        string blk_route
        string blk_prep_out_user
        string blk_prep_in_user
        string blk_vehicle_group
    }

    TripRecord {
        string  md_vsc_contract
        string  blk_int_number
        string  trp_int_number
        string  trp_number
        string  trp_pro_typ
        string  trp_route
        string  trp_route_public
        string  md_trp_via_variant
        string  trp_time_start
        string  trp_time_end
        string  Duration
        string  trp_lay_min_start
        string  trp_lay_min_end
        string  trp_distance
        string  md_trp_note
        string  md_trp_second_note
        string  trp_direction
        string  md_trp_vehicle_group_1
        string  trp_veh_grp_mandatory
        string  md_trp_vara
        string  md_trp_lisa    }

    TripStopRecord {
        string trp_int_number
        string md_tstp_place
        string tstp_stop_id
        string md_tstp_pass_time
        string tstp_distance
        string md_tstp_stopcode
        string ttp_note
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
    BookingRecord->>vehicle_schedule: md_vsc_sched_type -> päivämäärätyyppi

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
