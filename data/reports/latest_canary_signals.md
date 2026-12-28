# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T23:07:33.415643+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.41` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0336` n `13`; crypto_alt avg `-0.1183` n `240`; crypto_major avg `-0.0698` n `8`; equity avg `-0.0363` n `206`; fx avg `-0.0154` n `6`; index avg `-0.0037` n `27`; metal avg `0.0076` n `21`; unknown avg `0.4464` n `1376`
- 1h: commodity avg `-0.6841` n `13`; crypto_alt avg `0.2033` n `240`; crypto_major avg `0.1628` n `8`; equity avg `-0.0307` n `206`; fx avg `-0.0124` n `6`; index avg `-0.0069` n `27`; metal avg `0.0082` n `21`; unknown avg `0.0906` n `1374`
- 4h: commodity avg `-0.0725` n `13`; crypto_alt avg `0.509` n `240`; crypto_major avg `0.5894` n `8`; equity avg `0.3727` n `206`; fx avg `0.0112` n `6`; index avg `0.0306` n `27`; metal avg `0.0154` n `21`; unknown avg `0.5922` n `1176`
- 24h: commodity avg `-0.5896` n `13`; crypto_alt avg `-1.8109` n `240`; crypto_major avg `-1.4625` n `8`; equity avg `-0.9229` n `206`; fx avg `0.0624` n `6`; index avg `-0.0289` n `27`; metal avg `-0.3857` n `21`; unknown avg `10.3416` n `933`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
