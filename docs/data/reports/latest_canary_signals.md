# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T12:37:28.626808+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `0.2945` n `240`; crypto_major avg `0.1067` n `8`; equity avg `0.0902` n `206`; fx avg `-0.0078` n `6`; index avg `0.0117` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.0742` n `1410`
- 1h: commodity avg `0.0379` n `13`; crypto_alt avg `0.2437` n `240`; crypto_major avg `-0.0259` n `8`; equity avg `-0.1` n `206`; fx avg `-0.0282` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0622` n `21`; unknown avg `1.5217` n `1365`
- 4h: commodity avg `-0.1767` n `13`; crypto_alt avg `0.0316` n `240`; crypto_major avg `-0.7239` n `8`; equity avg `-0.5927` n `206`; fx avg `0.0339` n `6`; index avg `-0.0657` n `27`; metal avg `-0.2111` n `21`; unknown avg `13.3177` n `1353`
- 24h: commodity avg `-0.4978` n `13`; crypto_alt avg `1.2222` n `240`; crypto_major avg `-0.148` n `8`; equity avg `1.4469` n `206`; fx avg `-0.0877` n `6`; index avg `0.1358` n `27`; metal avg `0.4228` n `21`; unknown avg `1.4676` n `1104`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1281`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
