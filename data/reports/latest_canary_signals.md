# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T08:22:32.792127+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.061` n `13`; crypto_alt avg `0.2259` n `240`; crypto_major avg `0.0331` n `8`; equity avg `0.1518` n `170`; fx avg `-0.0088` n `6`; index avg `0.0127` n `27`; metal avg `-0.0315` n `21`; unknown avg `-0.0202` n `1275`
- 1h: commodity avg `-0.1323` n `13`; crypto_alt avg `0.2113` n `240`; crypto_major avg `-0.1915` n `8`; equity avg `0.2793` n `170`; fx avg `-0.0214` n `6`; index avg `0.0143` n `27`; metal avg `0.0107` n `21`; unknown avg `0.8993` n `1169`
- 4h: commodity avg `-0.1852` n `13`; crypto_alt avg `0.176` n `240`; crypto_major avg `0.0457` n `8`; equity avg `0.1843` n `170`; fx avg `0.0105` n `6`; index avg `0.0148` n `27`; metal avg `-0.0057` n `21`; unknown avg `173.7183` n `1151`
- 24h: commodity avg `-0.1997` n `13`; crypto_alt avg `1.747` n `240`; crypto_major avg `-0.4059` n `8`; equity avg `1.6103` n `170`; fx avg `-0.039` n `6`; index avg `0.2189` n `27`; metal avg `0.0361` n `21`; unknown avg `281.3458` n `1108`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
