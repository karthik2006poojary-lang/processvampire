# Safety

The Rust application is read-only. It gathers process and system information and stores optional monitoring samples in a local SQLite database. It does not terminate, suspend, or otherwise control processes.

CPU activity outlier hints are observational and do not classify software as unsafe. Energy suggestions are advisory; the app does not change Windows power plans or battery settings.

The executable requests administrator consent through its embedded Windows manifest to improve visibility into system processes. If consent is declined, Windows closes the launch request; no background service is installed.
