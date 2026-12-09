# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T11:52:30.297929+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1027` n `13`; crypto_alt avg `-0.0424` n `240`; crypto_major avg `-0.0407` n `8`; equity avg `-0.1827` n `169`; fx avg `0.0137` n `6`; index avg `-0.009` n `27`; metal avg `0.012` n `21`; unknown avg `0.0275` n `1274`
- 1h: commodity avg `0.0611` n `13`; crypto_alt avg `-0.1476` n `240`; crypto_major avg `0.0212` n `8`; equity avg `-0.048` n `169`; fx avg `0.0017` n `6`; index avg `0.001` n `27`; metal avg `-0.007` n `21`; unknown avg `254.4756` n `1260`
- 4h: commodity avg `-0.1967` n `13`; crypto_alt avg `-0.4281` n `240`; crypto_major avg `0.313` n `8`; equity avg `-0.2503` n `169`; fx avg `0.0317` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0791` n `21`; unknown avg `67.0351` n `1150`
- 24h: commodity avg `-0.3089` n `13`; crypto_alt avg `-1.8927` n `240`; crypto_major avg `0.4153` n `8`; equity avg `-1.9294` n `169`; fx avg `0.1785` n `6`; index avg `-0.133` n `27`; metal avg `-0.0542` n `21`; unknown avg `0.5301` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
