# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T03:37:32.765724+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.18` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.728` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0177` n `13`; crypto_alt avg `0.1119` n `240`; crypto_major avg `-0.0148` n `8`; equity avg `0.2019` n `169`; fx avg `-0.0046` n `6`; index avg `0.0128` n `27`; metal avg `0.0018` n `21`; unknown avg `3.8325` n `1270`
- 1h: commodity avg `0.0563` n `13`; crypto_alt avg `1.8515` n `240`; crypto_major avg `1.205` n `8`; equity avg `0.6014` n `169`; fx avg `0.0113` n `6`; index avg `0.0517` n `27`; metal avg `0.0131` n `21`; unknown avg `20.0114` n `1260`
- 4h: commodity avg `-0.0294` n `13`; crypto_alt avg `1.059` n `240`; crypto_major avg `-0.7978` n `8`; equity avg `0.9302` n `169`; fx avg `0.0795` n `6`; index avg `0.0776` n `27`; metal avg `0.1458` n `21`; unknown avg `20.4573` n `1242`
- 24h: commodity avg `-0.7751` n `13`; crypto_alt avg `-11.9982` n `240`; crypto_major avg `-13.0878` n `8`; equity avg `-2.2161` n `169`; fx avg `0.092` n `6`; index avg `-0.2444` n `27`; metal avg `0.7081` n `21`; unknown avg `0.2603` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
