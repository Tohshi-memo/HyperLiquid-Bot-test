# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T04:22:28.915600+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.6319` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.567` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.1866` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `0.0235` n `240`; crypto_major avg `0.1882` n `8`; equity avg `0.0381` n `169`; fx avg `-0.006` n `6`; index avg `0.0062` n `27`; metal avg `-0.0061` n `21`; unknown avg `6.1254` n `1259`
- 1h: commodity avg `0.0152` n `13`; crypto_alt avg `-0.512` n `240`; crypto_major avg `-0.0995` n `8`; equity avg `0.0226` n `169`; fx avg `-0.0092` n `6`; index avg `0.0088` n `27`; metal avg `-0.0107` n `21`; unknown avg `30.8787` n `1243`
- 4h: commodity avg `0.0656` n `13`; crypto_alt avg `0.4398` n `240`; crypto_major avg `2.6326` n `8`; equity avg `0.446` n `169`; fx avg `0.0198` n `6`; index avg `0.0879` n `27`; metal avg `0.0007` n `21`; unknown avg `27.2945` n `1239`
- 24h: commodity avg `0.1337` n `13`; crypto_alt avg `0.5468` n `240`; crypto_major avg `1.2219` n `8`; equity avg `0.1412` n `169`; fx avg `0.0406` n `6`; index avg `-0.0645` n `27`; metal avg `-0.0497` n `21`; unknown avg `252.7189` n `1040`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0723`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
