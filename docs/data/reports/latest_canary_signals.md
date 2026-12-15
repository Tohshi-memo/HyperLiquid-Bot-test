# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T12:52:39.634435+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.5168` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.3482` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.1092` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.0096` n `240`; crypto_major avg `0.2218` n `8`; equity avg `0.0996` n `169`; fx avg `-0.0067` n `6`; index avg `0.0135` n `27`; metal avg `0.0179` n `21`; unknown avg `0.3816` n `1278`
- 1h: commodity avg `0.0226` n `13`; crypto_alt avg `1.1095` n `240`; crypto_major avg `1.2894` n `8`; equity avg `0.7082` n `169`; fx avg `0.0097` n `6`; index avg `0.086` n `27`; metal avg `0.107` n `21`; unknown avg `1.024` n `1254`
- 4h: commodity avg `-0.106` n `13`; crypto_alt avg `1.933` n `240`; crypto_major avg `2.4108` n `8`; equity avg `0.3016` n `169`; fx avg `0.0174` n `6`; index avg `0.0358` n `27`; metal avg `0.0626` n `21`; unknown avg `0.9955` n `1242`
- 24h: commodity avg `-0.2941` n `13`; crypto_alt avg `-2.2447` n `240`; crypto_major avg `-1.9718` n `8`; equity avg `-0.8439` n `169`; fx avg `0.1108` n `6`; index avg `-0.1321` n `27`; metal avg `-0.2033` n `21`; unknown avg `0.6917` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1384`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
