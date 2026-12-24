# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T06:52:28.503610+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0083` n `13`; crypto_alt avg `-0.0671` n `240`; crypto_major avg `-0.2135` n `8`; equity avg `-0.0673` n `196`; fx avg `0.0043` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0005` n `21`; unknown avg `0.3913` n `1360`
- 1h: commodity avg `-0.054` n `13`; crypto_alt avg `-0.1305` n `240`; crypto_major avg `-0.2795` n `8`; equity avg `-0.1178` n `196`; fx avg `0.0241` n `6`; index avg `-0.0257` n `27`; metal avg `0.1269` n `21`; unknown avg `2.7937` n `1316`
- 4h: commodity avg `-0.1026` n `13`; crypto_alt avg `0.2516` n `240`; crypto_major avg `0.6066` n `8`; equity avg `-0.0282` n `196`; fx avg `0.0281` n `6`; index avg `-0.0242` n `27`; metal avg `0.2464` n `21`; unknown avg `0.8825` n `1287`
- 24h: commodity avg `-0.6935` n `13`; crypto_alt avg `1.5627` n `240`; crypto_major avg `1.5721` n `8`; equity avg `2.1931` n `196`; fx avg `0.005` n `6`; index avg `0.1796` n `27`; metal avg `0.9342` n `21`; unknown avg `5.5623` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
