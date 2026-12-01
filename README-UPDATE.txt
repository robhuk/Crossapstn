Operator identification correction

This update improves operator extraction from train-position records and Trainiac service responses. It reads nested operator objects, operator/T​​OC codes, and train IDs; maps recognised UK operator codes to display names; and uses the documented /v1/train endpoint with train_id where available or headcode plus origin/destination to disambiguate repeated headcodes. Failed lookups are not cached, so a later refresh can retry. Operator details remain dependent on what the upstream feed supplies.
