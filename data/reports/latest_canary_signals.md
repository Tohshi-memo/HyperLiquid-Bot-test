# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T00:07:34.278927+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.6234` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.3624` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.64` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `2.4615` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.3976` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0145` n `13`; crypto_alt avg `-0.173` n `240`; crypto_major avg `-0.2691` n `8`; equity avg `0.2329` n `188`; fx avg `0.0065` n `6`; index avg `0.0579` n `27`; metal avg `0.0223` n `21`; unknown avg `2.4155` n `1338`
- 1h: commodity avg `-0.04` n `13`; crypto_alt avg `-0.968` n `240`; crypto_major avg `-1.3303` n `8`; equity avg `0.0525` n `188`; fx avg `0.0138` n `6`; index avg `0.0673` n `27`; metal avg `0.0345` n `21`; unknown avg `0.4003` n `1340`
- 4h: commodity avg `-0.0822` n `13`; crypto_alt avg `2.7122` n `240`; crypto_major avg `3.5412` n `8`; equity avg `1.0797` n `188`; fx avg `-0.0054` n `6`; index avg `0.1384` n `27`; metal avg `0.1788` n `21`; unknown avg `8.5146` n `1190`
- 24h: commodity avg `0.6295` n `13`; crypto_alt avg `2.4115` n `240`; crypto_major avg `4.1148` n `8`; equity avg `-1.8286` n `188`; fx avg `0.0548` n `6`; index avg `-0.12` n `27`; metal avg `-0.1931` n `21`; unknown avg `4.7636` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
