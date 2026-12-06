# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T13:07:29.717906+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `4.3125` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `4.2651` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `3.7125` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `2.8239` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.7488` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `2.5834` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0198` n `13`; crypto_alt avg `-0.3855` n `240`; crypto_major avg `-0.0652` n `8`; equity avg `-0.0621` n `169`; fx avg `0.0015` n `6`; index avg `-0.0048` n `27`; metal avg `0.0165` n `21`; unknown avg `0.0896` n `1249`
- 1h: commodity avg `0.101` n `13`; crypto_alt avg `1.4627` n `240`; crypto_major avg `2.8498` n `8`; equity avg `0.2664` n `169`; fx avg `0.0114` n `6`; index avg `0.0407` n `27`; metal avg `0.0259` n `21`; unknown avg `1.0181` n `1249`
- 4h: commodity avg `0.0976` n `13`; crypto_alt avg `3.2408` n `240`; crypto_major avg `4.3627` n `8`; equity avg `0.6502` n `169`; fx avg `-0.0233` n `6`; index avg `0.078` n `27`; metal avg `0.0502` n `21`; unknown avg `256.5025` n `1183`
- 24h: commodity avg `0.1817` n `13`; crypto_alt avg `9.8099` n `240`; crypto_major avg `11.3657` n `8`; equity avg `1.9327` n `169`; fx avg `0.0692` n `6`; index avg `0.0977` n `27`; metal avg `0.1516` n `21`; unknown avg `71.2152` n `1079`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
