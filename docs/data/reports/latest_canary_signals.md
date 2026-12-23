# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T08:55:10.176952+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1209` n `13`; crypto_alt avg `-0.0009` n `240`; crypto_major avg `0.0048` n `8`; equity avg `0.0867` n `188`; fx avg `0.0137` n `6`; index avg `0.0217` n `27`; metal avg `0.0678` n `21`; unknown avg `0.0624` n `1372`
- 1h: commodity avg `-0.0422` n `13`; crypto_alt avg `0.1014` n `240`; crypto_major avg `-0.0542` n `8`; equity avg `-0.2275` n `188`; fx avg `0.0181` n `6`; index avg `-0.0155` n `27`; metal avg `0.0101` n `21`; unknown avg `0.193` n `1310`
- 4h: commodity avg `-0.3889` n `13`; crypto_alt avg `0.3423` n `240`; crypto_major avg `0.2796` n `8`; equity avg `0.1828` n `188`; fx avg `0.0425` n `6`; index avg `0.0305` n `27`; metal avg `0.2387` n `21`; unknown avg `2.095` n `1276`
- 24h: commodity avg `-0.2186` n `13`; crypto_alt avg `1.5361` n `240`; crypto_major avg `2.9134` n `8`; equity avg `-0.2784` n `188`; fx avg `-0.0269` n `6`; index avg `0.0439` n `27`; metal avg `0.0896` n `21`; unknown avg `3.4841` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1582`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
