# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T15:52:30.812061+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0029` n `13`; crypto_alt avg `0.0656` n `240`; crypto_major avg `0.177` n `8`; equity avg `0.0268` n `169`; fx avg `-0.0012` n `6`; index avg `0.001` n `27`; metal avg `-0.0004` n `21`; unknown avg `-0.397` n `1276`
- 1h: commodity avg `0.0076` n `13`; crypto_alt avg `0.0155` n `240`; crypto_major avg `-0.0361` n `8`; equity avg `-0.0339` n `169`; fx avg `-0.0001` n `6`; index avg `-0.0088` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.5302` n `1261`
- 4h: commodity avg `0.0645` n `13`; crypto_alt avg `0.2908` n `240`; crypto_major avg `0.4753` n `8`; equity avg `0.159` n `169`; fx avg `0.0121` n `6`; index avg `0.0004` n `27`; metal avg `0.0135` n `21`; unknown avg `18.2852` n `1243`
- 24h: commodity avg `-0.2566` n `13`; crypto_alt avg `0.4639` n `240`; crypto_major avg `2.541` n `8`; equity avg `0.6017` n `169`; fx avg `-0.0516` n `6`; index avg `0.0506` n `27`; metal avg `0.3607` n `21`; unknown avg `1.5238` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1474`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
