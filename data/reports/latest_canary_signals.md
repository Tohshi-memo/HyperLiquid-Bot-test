# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T09:52:29.401033+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.9665` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.883` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.7919` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-3.172` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.1353` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `3.0313` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_commodity_crypto_divergence: score `-3.0279` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `-2.3398` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0067` n `13`; crypto_alt avg `-1.0558` n `240`; crypto_major avg `-1.3051` n `8`; equity avg `-0.3677` n `168`; fx avg `-0.0114` n `6`; index avg `-0.0391` n `27`; metal avg `0.0381` n `21`; unknown avg `0.559` n `1263`
- 1h: commodity avg `-0.0591` n `13`; crypto_alt avg `-2.711` n `240`; crypto_major avg `-3.087` n `8`; equity avg `-0.7472` n `168`; fx avg `-0.0211` n `6`; index avg `-0.0557` n `27`; metal avg `0.085` n `21`; unknown avg `161.6038` n `1247`
- 4h: commodity avg `-0.0473` n `13`; crypto_alt avg `-3.1002` n `240`; crypto_major avg `-3.9303` n `8`; equity avg `-0.795` n `168`; fx avg `-0.0198` n `6`; index avg `-0.1384` n `27`; metal avg `0.0362` n `21`; unknown avg `0.8593` n `1171`
- 24h: commodity avg `-0.576` n `13`; crypto_alt avg `-5.1695` n `240`; crypto_major avg `-7.7767` n `8`; equity avg `1.8913` n `168`; fx avg `-0.2982` n `6`; index avg `0.1305` n `27`; metal avg `0.8489` n `21`; unknown avg `286.4671` n `963`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0531`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0498`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0497`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.049`, n `668`, weak_sample_signal
