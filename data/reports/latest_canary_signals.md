# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T10:52:28.014553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.561` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.3116` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.303` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.5715` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0134` n `13`; crypto_alt avg `0.1826` n `240`; crypto_major avg `-0.0408` n `8`; equity avg `0.0578` n `168`; fx avg `-0.0152` n `6`; index avg `-0.0588` n `27`; metal avg `0.0556` n `21`; unknown avg `0.1806` n `1265`
- 1h: commodity avg `-0.0138` n `13`; crypto_alt avg `0.4062` n `240`; crypto_major avg `0.1957` n `8`; equity avg `0.2793` n `168`; fx avg `0.0148` n `6`; index avg `-0.0098` n `27`; metal avg `0.3132` n `21`; unknown avg `177.2814` n `1129`
- 4h: commodity avg `-0.1565` n `13`; crypto_alt avg `-2.4499` n `240`; crypto_major avg `-3.4681` n `8`; equity avg `-0.8966` n `168`; fx avg `-0.0462` n `6`; index avg `-0.1651` n `27`; metal avg `0.0929` n `21`; unknown avg `185.7158` n `1085`
- 24h: commodity avg `-0.5938` n `13`; crypto_alt avg `-4.8266` n `240`; crypto_major avg `-7.5134` n `8`; equity avg `2.2809` n `168`; fx avg `-0.2756` n `6`; index avg `0.1232` n `27`; metal avg `1.0646` n `21`; unknown avg `279.254` n `949`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0531`, n `668`, weak_sample_signal
