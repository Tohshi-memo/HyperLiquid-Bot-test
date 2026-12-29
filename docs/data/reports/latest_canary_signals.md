# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T06:22:47.498108+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.52` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0339` n `13`; crypto_alt avg `0.0279` n `240`; crypto_major avg `0.0246` n `8`; equity avg `0.0395` n `206`; fx avg `0.0082` n `6`; index avg `0.0155` n `27`; metal avg `0.033` n `21`; unknown avg `0.4638` n `1408`
- 1h: commodity avg `-0.0691` n `13`; crypto_alt avg `-0.357` n `240`; crypto_major avg `-0.1835` n `8`; equity avg `-0.0011` n `206`; fx avg `0.0175` n `6`; index avg `0.017` n `27`; metal avg `0.1646` n `21`; unknown avg `0.4375` n `1358`
- 4h: commodity avg `0.0402` n `13`; crypto_alt avg `0.4935` n `240`; crypto_major avg `0.3213` n `8`; equity avg `0.3655` n `206`; fx avg `-0.036` n `6`; index avg `0.0482` n `27`; metal avg `0.3317` n `21`; unknown avg `2.4433` n `1332`
- 24h: commodity avg `-0.34` n `13`; crypto_alt avg `0.7917` n `240`; crypto_major avg `0.5427` n `8`; equity avg `1.2956` n `206`; fx avg `-0.0645` n `6`; index avg `0.1645` n `27`; metal avg `0.2465` n `21`; unknown avg `7.1953` n `928`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
