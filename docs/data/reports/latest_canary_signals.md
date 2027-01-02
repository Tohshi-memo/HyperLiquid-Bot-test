# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T19:37:32.042050+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.12` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.4761` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.8412` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `0.0546` n `240`; crypto_major avg `0.0718` n `8`; equity avg `0.0107` n `212`; fx avg `-0.0013` n `6`; index avg `0.0035` n `27`; metal avg `0.0067` n `21`; unknown avg `11.1106` n `1548`
- 1h: commodity avg `0.1929` n `13`; crypto_alt avg `-0.3708` n `240`; crypto_major avg `-0.5744` n `8`; equity avg `-0.0453` n `212`; fx avg `0.0036` n `6`; index avg `0.0065` n `27`; metal avg `-0.0292` n `21`; unknown avg `9.8298` n `1524`
- 4h: commodity avg `-0.5718` n `13`; crypto_alt avg `1.839` n `240`; crypto_major avg `1.9043` n `8`; equity avg `0.5253` n `212`; fx avg `0.0076` n `6`; index avg `0.0663` n `27`; metal avg `0.0631` n `21`; unknown avg `15.7705` n `1438`
- 24h: commodity avg `2.3067` n `13`; crypto_alt avg `-4.4606` n `240`; crypto_major avg `-4.2019` n `8`; equity avg `-2.1915` n `212`; fx avg `-0.0584` n `6`; index avg `-0.3109` n `27`; metal avg `-0.2401` n `21`; unknown avg `159.7161` n `1037`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2229`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1735`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1389`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1378`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
