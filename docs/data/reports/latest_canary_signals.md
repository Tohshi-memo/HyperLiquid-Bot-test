# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T14:52:31.625475+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_commodity_crypto_divergence: score `-2.3793` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `2.3714` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-2.3539` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-1.914` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0035` n `13`; crypto_alt avg `-0.6485` n `240`; crypto_major avg `-0.7131` n `8`; equity avg `-0.1157` n `170`; fx avg `0.0046` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0084` n `21`; unknown avg `1.1805` n `1287`
- 1h: commodity avg `-0.0153` n `13`; crypto_alt avg `-1.6369` n `240`; crypto_major avg `-2.3946` n `8`; equity avg `-0.4806` n `170`; fx avg `0.008` n `6`; index avg `-0.0232` n `27`; metal avg `-0.0407` n `21`; unknown avg `5.5871` n `1269`
- 4h: commodity avg `0.0463` n `13`; crypto_alt avg `-0.52` n `240`; crypto_major avg `-0.8747` n `8`; equity avg `-0.2215` n `170`; fx avg `0.0198` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0013` n `21`; unknown avg `0.7057` n `1259`
- 24h: commodity avg `0.0466` n `13`; crypto_alt avg `-1.5396` n `240`; crypto_major avg `-1.731` n `8`; equity avg `-0.7404` n `170`; fx avg `0.0068` n `6`; index avg `-0.0467` n `27`; metal avg `-0.037` n `21`; unknown avg `1.2479` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
