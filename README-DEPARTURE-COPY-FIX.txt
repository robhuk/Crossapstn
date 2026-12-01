Departure copy error fix

Fixed ReferenceError: departureCopySequence was not declared. The departure renderer now has an initialised sequence counter and Map registry for per-service clipboard text. This prevents departure rendering from failing before the board can display. Updated service-worker cache version to force clients to load the corrected script.
