# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T16:07:24.659970+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0107` n `13`; crypto_alt avg `-0.0839` n `240`; crypto_major avg `-0.0948` n `8`; equity avg `-0.0625` n `169`; fx avg `0.0001` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0078` n `21`; unknown avg `0.5476` n `1243`
- 1h: commodity avg `-0.0118` n `13`; crypto_alt avg `-0.233` n `240`; crypto_major avg `-0.2776` n `8`; equity avg `-0.1836` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0232` n `27`; metal avg `-0.0054` n `21`; unknown avg `0.0119` n `1241`
- 4h: commodity avg `0.0242` n `13`; crypto_alt avg `0.0516` n `240`; crypto_major avg `0.3711` n `8`; equity avg `0.0255` n `169`; fx avg `0.0028` n `6`; index avg `-0.0107` n `27`; metal avg `-0.0014` n `21`; unknown avg `333.8007` n `1246`
- 24h: commodity avg `0.0341` n `13`; crypto_alt avg `0.0825` n `240`; crypto_major avg `-0.0616` n `8`; equity avg `0.0253` n `169`; fx avg `0.0057` n `6`; index avg `0.0015` n `27`; metal avg `0.021` n `21`; unknown avg `4.5353` n `1090`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1476`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1451`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
